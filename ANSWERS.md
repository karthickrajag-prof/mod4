# Answers

1. `Average` starts at `i = 1`, so the first mark is skipped. Start at `0`.
2. `total / marks.Count` is integer division. Use `(double)total / marks.Count`.
3. `HasPassed` uses `>`. It should be `>=`.
4. Kumar has no marks, which crashes the app. Check before calculating,
   inside the `foreach` in `Program.cs`:

```csharp
if (student.Marks.Count == 0)
{
    Console.WriteLine($"{student.Name,-8} no marks");
    continue;
}
```
