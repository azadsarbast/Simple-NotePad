# Simple NotePad

A lightweight Windows desktop text editor built with C# and Windows Forms.

## Requirements

- Windows 10 or later
- .NET 8 SDK to build and run from source

## Run

From the project folder, run:

```powershell
dotnet run --project NotePad.csproj
```

To build the solution without launching the app:

```powershell
dotnet build NotePad.sln
```

You can also open `NotePad.sln` in Visual Studio and run the `NotePad` project.

## Features

- Open and save plain text files
- Copy, paste, and cut text
- Preview printing
- Change the font, toggle bold and underline, and choose text and background colors
- Change text direction and adjust zoom

Toolbar images are stored in the `Resources` folder and copied beside the app during build. The project uses built-in Windows Forms controls and does not need the original Bunifu DLL.
