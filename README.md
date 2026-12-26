# Kutup-Rez

We built KütüpRez as part of our Object-Oriented Programming course at Gazi University. It is a library reservation system where students can book individual study spaces or group rooms.

## What you can do

- Find available chairs and rooms across five floors.
- Make, view and cancel reservations.
- Manage student accounts and reservations as an administrator.
- View library occupancy and export reports.

The program checks reservation times and capacity, saves records locally and shows reservation reminders.

## Getting started

You'll need Java 21 (JDK 21). No extra libraries are required.

Open the project in IntelliJ IDEA, select JDK 21, mark `src` as Sources Root and run `src/app/Main.java` from the project root.

Or run these commands from the project folder using PowerShell:

```powershell
New-Item -ItemType Directory -Force out
javac -encoding UTF-8 -d out (Get-ChildItem src -Recurse -Filter *.java).FullName
java -cp out app.Main
```

On Linux or macOS:

```bash
mkdir -p out
javac -encoding UTF-8 -d out $(find src -name '*.java')
java -cp out app.Main
```

## Team

- Elman Shokri
- Duresa Gemeda Mamo
