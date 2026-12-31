# StudentMarks: build and debugging practice

Needs the .NET 10 SDK (check with `dotnet --version`).

```
dotnet restore
dotnet build
dotnet run --project src/StudentMarks.App
dotnet watch --project src/StudentMarks.App run -- --live
dotnet publish src/StudentMarks.App -c Release -o publish
```

The first restore needs internet access to download Newtonsoft.Json.

## Your tasks
The code has bugs on purpose. The correct output is:

| Student | Average | Highest | Result |
|---|---|---|---|
| Asha  | 90.00 | 100 | PASS |
| Ravi  | 40.00 | 45  | PASS |
| Meena | 60.33 | 66  | PASS |
| Kumar | no marks | - | no result |

1. Run the app and read the exception and its stack trace.
2. Put a breakpoint in `Average` and watch `i`, `total` and `marks.Count`.
3. Add a conditional breakpoint on the `foreach` line body: `student.Name == "Ravi"`.
4. Add a logpoint: `{student.Name}: {average}`.
5. Fix every bug. Check `ANSWERS.md` only after trying.
