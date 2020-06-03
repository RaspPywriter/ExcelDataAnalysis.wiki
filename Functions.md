### Count
To count the number of cells that contain numbers
=Count(A1:A3)

### Countif
To count cells based on one criteria (for example, greater than 9)
=Countif(A1:A3, ">9")

### Countifs
To count cells based on multiple criteria (for example, green and greater than 9), use the following COUNTIFS function.
=Countifs(A1:A3, "green", B1:B3, ">9")

### Sumif
To sum cells based on one criteria (for example, greater than 9), use the following SUMIF function (two arguments).
=SUMIf(B1:B3, ">9")

### Sum
To sum a range of cells, use the SUM function.

### Sumifs
To sum cells based on multiple criteria (for example, circle and red), use the following SUMIFS function (first argument is the range to sum).

Example
=SumIfs(C1:C3, A1:A3, "circle", B1:B5, "red")


