---
title: "Windows APIs Beyond the Documentation: Tracing CreateFileW to the Native Interface"
subtitle: "An evidence-led reverse-engineering walkthrough from a PE import to NtCreateFile and Win32 error translation"
slug: "windows-createfilew-native-trace"
description: "Trace a CreateFileW call from a PE import through KERNELBASE to NtCreateFile, then follow STATUS_OBJECT_NAME_NOT_FOUND as it becomes Win32 error 2."
status: published
publishedAt: 2026-10-28
topics:
  - reverse-engineering
  - systems-tooling
articleType: investigation
technicalContext: "Windows 10 Home Single Language build 26200 (64-bit), MSYS2 GCC 16.2.0, GNU Binutils objdump 2.47.20260726, WinDbg 1.2610.1001.0, and a PE32+ specimen built as api_trace.exe."
limitations: "This investigation covers one executable and one observed execution on the recorded Windows build. It does not establish the I/O manager, filesystem-driver or storage-stack implementation, and it does not claim that internal offsets or helper sequences remain stable across Windows builds. The successful-handle, native-failure and status-conversion observations are reported from the saved debugger transcript rather than separate figures. Only the five included captures are presented as screenshots."
references:
  - title: "CreateFileW function — Microsoft Learn"
    url: "https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-createfilew"
    annotation: "The documented Win32 file-creation interface used by the specimen."
  - title: "NtCreateFile function — Microsoft Learn"
    url: "https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/ntifs/nf-ntifs-ntcreatefile"
    annotation: "The native routine reached at the runtime breakpoint."
  - title: "OBJECT_ATTRIBUTES structure — Microsoft Learn"
    url: "https://learn.microsoft.com/en-us/windows/win32/api/ntdef/ns-ntdef-_object_attributes"
    annotation: "The native structure inspected through the R8 argument at NtCreateFile."
  - title: "UNICODE_STRING structure — Microsoft Learn"
    url: "https://learn.microsoft.com/en-us/windows/win32/api/ntdef/ns-ntdef-_unicode_string"
    annotation: "The counted UTF-16 string representation decoded from the object attributes."
  - title: "NTSTATUS values — Microsoft Learn"
    url: "https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-erref/596a1078-e883-4972-9bbc-49e60bebca55"
    annotation: "Reference for interpreting the native status values observed at the breakpoint."
  - title: "GetLastError function — Microsoft Learn"
    url: "https://learn.microsoft.com/en-us/windows/win32/api/errhandlingapi/nf-errhandlingapi-getlasterror"
    annotation: "The application-facing error interface compared with the native return status."
  - title: "PE Format — Microsoft Learn"
    url: "https://learn.microsoft.com/en-us/windows/win32/debug/pe-format"
    annotation: "The executable format specification used while reading the image metadata and imports."
---

A call to `CreateFileW` looks simple from the application side. A program supplies a path, access rights, sharing mode, creation disposition and flags. It receives either a handle or `INVALID_HANDLE_VALUE`. If the call fails, `GetLastError()` provides a Win32 error code.

That interface is useful, but it hides most of the work that makes the request happen.

For reverse engineering, the interesting questions are lower-level:

- How is the API represented in the executable?
- Where does the program actually call it?
- What happens between the documented Win32 function and the native system-call interface?
- How is a file path represented when it reaches `NtCreateFile`?
- What does success look like in the returned status and handle?
- How does a native failure become the familiar Win32 error returned by `GetLastError()`?

I used a small native Windows executable as a controlled specimen and followed one successful file-open request and one missing-file failure. Static inspection was performed with GNU `objdump`; runtime tracing was performed with WinDbg.

This investigation is part of the [Reverse Engineering](/topics/reverse-engineering/) and [Systems & Tooling](/topics/systems-tooling/) fieldnotes. It builds on the PE structure and import-table material in [Windows Executable Analysis: PE Format and Runtime](/articles/understanding-windows-executables/), but it goes further by following the call at runtime.

The goal was not to reverse engineer the entire Windows I/O subsystem. It was to establish a defensible, reproducible trace of this particular request and distinguish what the binary proves from what runtime observation proves.

## Evidence labels used here

The article separates three kinds of statement:

- **Verified** — read directly from the executable, the saved debugger output, or the observed run.
- **Inferred** — an interpretation of those observations.
- **Not examined** — outside the scope of this experiment.

The labels matter because a disassembly listing and a single debugger run answer different questions. Neither one proves the complete behavior of the operating system.

## 1. The specimen and test conditions

The specimen is deliberately small. It calls `CreateFileW` on a fixed path:

`C:\API-Reversing\test.txt`

The program requests read access, allows read sharing, uses `OPEN_EXISTING`, and asks for normal file attributes. It prints a success message if a valid handle is returned. Otherwise, it calls `GetLastError()` and prints the resulting error.

The relevant source is:

```c
#include <windows.h>
#include <stdio.h>

int main(void)
{
    const wchar_t *path = L"C:\\API-Reversing\\test.txt";

    HANDLE hFile = CreateFileW(
        path,
        GENERIC_READ,
        FILE_SHARE_READ,
        NULL,
        OPEN_EXISTING,
        FILE_ATTRIBUTE_NORMAL,
        NULL
    );

    if (hFile == INVALID_HANDLE_VALUE)
    {
        DWORD error = GetLastError();
        wprintf(L"CreateFileW failed. Error: %lu\n", error);
        return 1;
    }

    wprintf(L"File opened successfully.\n");
    CloseHandle(hFile);
    return 0;
}
```

The test was run in two conditions:

1. `test.txt` existed, so the open request could succeed.
2. `test.txt` did not exist, so the same request failed.

This controlled change matters. The executable and API arguments remain the same; the existence of the target file is the condition being changed.

### Build and environment

The specimen was built using MSYS2 GCC 16.2.0 and GNU Binutils `objdump` 2.47.20260726. The recorded executable is a 64-bit PE32+ console executable with nine sections.

The recorded Windows environment reports:

- Product name: Windows 10 Home Single Language
- Version field: `2009`
- Build number: `26200`
- Architecture: 64-bit

The product-name and build-number combination is reproduced as reported by the machine rather than normalized into a different Windows release label.

The executable was 38,822 bytes. Its SHA-256 digest was:

`5533cf484c4a787eee96af0be6ebed2a00af21e00459df4d29783ad4f6262685`

A hash is included because reverse-engineering results are tied to the exact specimen. If the binary is rebuilt, even with source code that appears unchanged, the hash should be checked again before comparing addresses or disassembly.

<figure>
  <a href="/images/windows-createfilew-native-trace/environment-and-specimen-identity.png">
    <img
      src="/images/windows-createfilew-native-trace/environment-and-specimen-identity.webp"
      width="1232"
      height="485"
      decoding="async"
      alt="PowerShell session showing Windows 10 Home Single Language version 2009, build 26200, 64-bit architecture, api_trace.exe length 38822, and the SHA-256 digest 5533CF484C4A787EEE96AF0BE6EBED2A00AF21E00459DF4D29783AD4F6262685."
      loading="lazy"
    />
  </a>
  <figcaption>
    The recorded Windows environment and specimen identity. The uppercase hash
    in PowerShell is the same value as the lowercase digest in the text.
  </figcaption>
</figure>

The toolchain versions were captured separately:

<figure>
  <a href="/images/windows-createfilew-native-trace/toolchain-versions.png">
    <img
      src="/images/windows-createfilew-native-trace/toolchain-versions.webp"
      width="731"
      height="216"
      decoding="async"
      alt="Terminal output from gcc --version and objdump --version: gcc.exe revision 6, built by the MSYS2 project, version 16.2.0, and GNU objdump from GNU Binutils 2.47.20260726."
      loading="lazy"
    />
  </a>
  <figcaption>
    The compiler and objdump versions recorded for this build.
  </figcaption>
</figure>

Status: the environment, executable size, hash and tool versions are **Verified** from the recorded captures.

## 2. Start with the PE: the import is a lead, not the whole implementation

Before debugging, inspect the executable as a PE file.

The specimen is PE32+ for AMD64. Its image base is `0x140000000`, its entry-point RVA is `0x1490`, and its image size is `0xA000`. The image contains nine sections, including `.text`, `.rdata`, `.pdata`, `.xdata`, `.idata`, `.rsrc` and `.reloc`.

The import table identifies `KERNEL32.dll` as the importing module for `CreateFileW`. In this specimen, the import has hint `0x00E2` and its Import Address Table slot is at RVA `0x7238`. With the image base used by this binary, that corresponds to VA `0x140007238`.

This tells us that the executable has an imported reference to `CreateFileW`. It does not, by itself, reveal the implementation of `CreateFileW`, the native call it may eventually make, or the kernel-side path taken by the request.

That distinction is important in reverse engineering: an import table tells us what external symbol the program expects to use. It is not a call graph of the operating system.

Status: the PE metadata and import entry are **Verified** from the saved static inspection. The runtime path is **Not examined** in this section.

## 3. Find the call site and follow the import thunk

The disassembly provides the next piece of evidence.

In the specimen, the call site is at VA `0x140001ef8`:

```asm
140001ee4  mov edx,0x80000000
140001ee9  lea rcx,[rip+0x1120]       ; 140003010
140001ef0  mov DWORD PTR [rsp+0x20],0x3
140001ef8  call QWORD PTR [rip+0x533a] ; IAT: 140007238
```

On the Windows x64 calling convention, the first four integer or pointer arguments are passed in `RCX`, `RDX`, `R8` and `R9`; further arguments are passed on the stack. The disassembly shows the path pointer being placed in `RCX`, the desired-access value in `EDX`, and stack arguments being prepared before the indirect call.

The imported symbol also has a thunk at `0x140001ea8`:

```asm
140001ea8  jmp QWORD PTR [rip+0x538a] ; 140007238
```

The thunk is a short jump through the same IAT slot. It is useful to recognize this pattern because a function label in a disassembler may represent a small import stub rather than the body of the Windows API.

For this binary, the important static facts are:

- `CreateFileW` is imported from `KERNEL32.dll`.
- The IAT slot is at VA `0x140007238`.
- The application call site is at VA `0x140001ef8`.
- The import thunk at VA `0x140001ea8` jumps through that IAT slot.

Static analysis establishes where the application makes the call. Runtime analysis is needed to see where execution goes next.

<figure>
  <a href="/images/windows-createfilew-native-trace/application-callsite-and-thunk.png">
    <img
      src="/images/windows-createfilew-native-trace/application-callsite-and-thunk.webp"
      width="881"
      height="327"
      decoding="async"
      alt="objdump Intel-syntax output for api_trace.exe: the CreateFileW thunk at 140001ea8 jumps through the IAT slot at 140007238, and the application call at 140001ef8 calls the same slot after loading RCX, EDX and stack arguments."
      loading="lazy"
    />
  </a>
  <figcaption>
    The objdump listing shows both the import thunk and the application call
    site using the same IAT slot.
  </figcaption>
</figure>

Status: the thunk, IAT slot, call site and argument setup are **Verified** from the disassembly.

## 4. Move from the application into the Windows call path

I launched the specimen under WinDbg and set a breakpoint on `ntdll!NtCreateFile`.

When the breakpoint was hit, the call stack showed the request passing through these frames:

```text
ntdll!NtCreateFile
KERNELBASE!CreateFileInternal+0x373
KERNELBASE!CreateFileW+0x97
api_trace+0x1efe
api_trace+0x1164
KERNEL32!BaseThreadInitThunk+0x17
ntdll!RtlUserThreadStart+0x2c
```

This is the most useful transition in the investigation. The application did not jump directly from its own code into a kernel implementation named `CreateFileW`. The observed user-mode path passed through `KERNELBASE`, then reached the `ntdll` native API stub `NtCreateFile`.

The stack is evidence from this execution on this Windows build. It should not be treated as a promise that every Windows version, architecture, or call configuration will produce identical internal frames or offsets.

<figure>
  <a href="/images/windows-createfilew-native-trace/windbg-runtime-stack.png">
    <img
      src="/images/windows-createfilew-native-trace/windbg-runtime-stack.webp"
      width="900"
      height="1010"
      decoding="async"
      alt="WinDbg command window at a breakpoint on ntdll!NtCreateFile. The k and kp stack traces show NtCreateFile, KERNELBASE!CreateFileInternal+0x373, KERNELBASE!CreateFileW+0x97, api_trace+0x1efe, api_trace+0x1164, BaseThreadInitThunk and RtlUserThreadStart."
      loading="lazy"
    />
  </a>
  <figcaption>
    The observed runtime stack connects the application call to KERNELBASE and
    the ntdll native routine.
  </figcaption>
</figure>

Status: the stack frames and breakpoint hit are **Verified** for this execution. Their stability across builds is **Not examined**.

## 5. Decode the native request

At the `NtCreateFile` entry breakpoint, the x64 register arguments were:

| Register | Role observed at the native entry     |
| -------- | ------------------------------------- |
| `RCX`    | Pointer to the output handle location |
| `RDX`    | Desired access mask                   |
| `R8`     | Pointer to `OBJECT_ATTRIBUTES`        |
| `R9`     | Pointer to `IO_STATUS_BLOCK`          |

For the captured failure request, `RDX` was `0x80100080`. The `OBJECT_ATTRIBUTES` structure had a length of `0x30`, a null root directory, an object-name pointer, attributes `0x40`, a null security descriptor and a pointer to a security quality-of-service structure.

The object name was decoded from the `UNICODE_STRING` referenced by `OBJECT_ATTRIBUTES`:

`\??\C:\API-Reversing\test.txt`

The `UNICODE_STRING` reported a length of `0x3a` bytes and a maximum length of `0x3c` bytes. Its buffer contained the native-form path shown above.

The `SECURITY_QUALITY_OF_SERVICE` structure reported:

- Length: `0xC`
- Impersonation level: `2` (`SecurityImpersonation`)
- Context tracking mode: `1`
- Effective only: `1`

This is more informative than simply seeing the original Win32 path in source code. At the native boundary, the request is represented using native structures and a native object name.

A note on interpretation: the `OBJECT_ATTRIBUTES` fields and the pointed-to structures were decoded from the captured process memory. The path string is directly observed. The meaning of every internal field in every possible call configuration is outside the scope of this one trace.

<figure>
  <a href="/images/windows-createfilew-native-trace/windbg-native-request.png">
    <img
      src="/images/windows-createfilew-native-trace/windbg-native-request.webp"
      width="900"
      height="1014"
      decoding="async"
      alt="WinDbg session showing the NtCreateFile stack and register values RCX, RDX, R8 and R9. The UNICODE_STRING at r8+0x10 has Length 0x3a, MaximumLength 0x3c and a buffer containing \??\C:\API-Reversing\test.txt; the SECURITY_QUALITY_OF_SERVICE fields show length 0xc, impersonation level 2, context tracking mode 1 and effective-only 1."
      loading="lazy"
    />
  </a>
  <figcaption>
    The native request structures decoded from the captured process memory.
    WinDbg did not resolve a type name for <code>_OBJECT_ATTRIBUTES</code>, so
    the fields were decoded through the pointer.
  </figcaption>
</figure>

Status: the register values, path string and structure fields are **Verified** from the capture. The interpretation of the structure roles follows the documented interfaces and is **Inferred** where the debugger did not resolve a type.

## 6. Successful request: status, handle and I/O result

With `test.txt` present, the native call returned:

- `RAX = 0`, indicating `STATUS_SUCCESS`.
- The output handle location contained `0xC0`.
- The `IO_STATUS_BLOCK` information field was `1`.

WinDbg's `!handle` extension identified handle `0xC0` as a File handle. The reported granted access was `0x120089`, displayed by WinDbg as `ReadControl`, `Synch`, `Read/List`, `ReadEA` and `ReadAttr`.

The application then printed:

```text
File opened successfully.
```

The important point is that the successful result is not just the application's message. The native return status, output handle, I/O status information and handle-object inspection provide lower-level evidence that a file handle was produced.

The access mask shown by `!handle` is the granted access reported for this handle. It should not be casually equated with the original `GENERIC_READ` constant: generic access rights are mapped, and the resulting granted-access mask is what the debugger reported for the opened object.

Status: the native return, handle value, I/O information and handle type are **Verified** from the saved debugger transcript. The exact access-mapping path is **Not examined**.

## 7. Failure request: native status is not the Win32 error

The second run used the same executable and requested path, but the target file was absent.

At the application level, the program printed:

```text
CreateFileW failed. Error: 2
```

That `2` is the Win32 error value `ERROR_FILE_NOT_FOUND`.

At the native boundary, however, the observed `NtCreateFile` return was:

`0xC0000034` — `STATUS_OBJECT_NAME_NOT_FOUND`

The output handle location contained `0xFFFFFFFFFFFFFFFF`, the value corresponding to `INVALID_HANDLE_VALUE` in this context. The captured `IO_STATUS_BLOCK` fields displayed zero after the call; those fields are not the authoritative return status for this failure. The authoritative native status is the function's return value in `RAX`.

This is a useful reverse-engineering distinction. The native status and the Win32 error are related, but they are not the same numeric code or namespace.

Status: both application-level outputs and both native status values are **Verified** from the recorded runs. The claim that every failure follows this exact path is **Not examined**.

## 8. Trace the error translation in KERNELBASE

The failure trace was followed beyond `NtCreateFile` into `KERNELBASE!CreateFileInternal`.

The disassembly showed the native status being preserved in `EBX`. The failure path eventually reached:

```asm
KERNELBASE!CreateFileInternal+0x568:
mov ecx,ebx
call KERNELBASE!BaseSetLastNTError
```

At entry to `BaseSetLastNTError`, the `RCX` argument contained `0xC0000034`.

The function's disassembly was:

```asm
KERNELBASE!BaseSetLastNTError:
call qword ptr [KERNELBASE!_imp_RtlNtStatusToDosError]
mov ecx,eax
mov ebx,eax
call qword ptr [KERNELBASE!_imp_RtlSetLastWin32Error]
mov eax,ebx
ret
```

The debugger showed the return from `RtlNtStatusToDosError` in `EAX` as `2`. That value was then moved into `ECX` and passed to `RtlSetLastWin32Error`.

This is the key bridge observed in this run:

1. `NtCreateFile` returned `STATUS_OBJECT_NAME_NOT_FOUND` (`0xC0000034`).
2. `CreateFileInternal` passed that NTSTATUS to `BaseSetLastNTError`.
3. `BaseSetLastNTError` called `RtlNtStatusToDosError`.
4. The conversion returned `2`.
5. `BaseSetLastNTError` passed `2` to `RtlSetLastWin32Error`.
6. The application subsequently observed `GetLastError() == 2`.

This is direct evidence of the conversion path for this failure on the tested system. It is not a claim that every Win32 API uses this exact helper or that every native failure maps through this exact sequence.

Status: the helper sequence and observed values are **Verified** for this trace. Generalizing the sequence to other APIs or Windows builds is **Not examined**.

## 9. What this trace establishes—and what it does not

This experiment establishes a concrete path for one `CreateFileW` call in one x64 Windows environment:

- The PE import table contains `CreateFileW` from `KERNEL32.dll`.
- The application's disassembly contains an indirect call through the `CreateFileW` IAT slot.
- The observed runtime stack passes through `KERNELBASE!CreateFileW` and `KERNELBASE!CreateFileInternal` before reaching `ntdll!NtCreateFile`.
- At native entry, the file name is represented through `OBJECT_ATTRIBUTES` and a `UNICODE_STRING`.
- The successful call returned `STATUS_SUCCESS` and produced a File handle.
- The missing-file call returned `STATUS_OBJECT_NAME_NOT_FOUND`.
- In the observed failure path, `BaseSetLastNTError` used `RtlNtStatusToDosError` and `RtlSetLastWin32Error`; the converted Win32 error was `2`.

It does not establish the complete implementation of the Windows I/O manager, the filesystem driver path, storage-stack behavior, or every possible branch inside `CreateFileInternal`. It also does not establish that internal function offsets or helper sequences remain stable across Windows builds.

That boundary is intentional. A good reverse-engineering write-up should not turn one observed execution into a universal statement about the operating system.

## Conclusion

The documented `CreateFileW` interface is only the visible starting point. By combining PE inspection, disassembly and runtime debugging, it is possible to follow a specific file-open request beyond the imported API name.

The most revealing part of this investigation was the failure path. The application reported a familiar Win32 error, but the native call returned a different NTSTATUS. WinDbg exposed the conversion performed by `BaseSetLastNTError`, including the call to `RtlNtStatusToDosError` and the subsequent update through `RtlSetLastWin32Error`.

For reverse engineering, that is the practical value of tracing APIs rather than stopping at their documentation: it replaces assumptions about what an API probably does with evidence from the binary and the execution itself.

## Reproduction notes

The specimen source is `source/api_trace.c`. The tested binary is `build/api_trace.exe`. The investigation logs record the build metadata, hash, PE information, disassembly, successful run, failure run, native failure capture, object attributes and handle analysis.

To reproduce the two application-level outcomes, place `test.txt` at `C:\API-Reversing\test.txt` for the success case. Rename or remove it for the failure case. Run the same executable in both conditions. For debugger-level observations, launch the executable under WinDbg and break on `ntdll!NtCreateFile`.

Because internal Windows implementation details can change, record the OS build, executable hash and exact debugger output when repeating the experiment.
