Visual C++ 2013 runtime (x86), copied next to ScriptManager.exe
===============================================================

Files : msvcr120.dll, msvcp120.dll  (version 12.00.40664.0, Visual C++ 2013 Update 5, x86)

Use
  Microsoft.SqlServer.BatchParser.dll (native, x86, from the SMO NuGet package) has
  MSVCR120.dll and MSVCP120.dll in its import table. ScriptManager.csproj copies the
  two files to the output folder, next to BatchParser.dll, so that they are found
  in the folder of the exe.

Origin
  Copies of C:\Windows\SysWOW64\msvcr120.dll and msvcp120.dll of a Windows machine
  where the Visual C++ 2013 Redistributable (x86) is installed. Authenticode
  signature: valid, signer Microsoft Corporation.
  SHA-256 msvcr120.dll : 82225EC7E2DA43A7A72A3D523698747512523AFA488767CA6839C63A7A5706FA
  SHA-256 msvcp120.dll : 0E535E147D253FC645CCB9406C888AEE374AB1F3F9D99DC057A2B19CF401458B

Support
  Visual C++ 2013 is out of Microsoft support since April 2024. These copies are not
  updated by Windows Update.
