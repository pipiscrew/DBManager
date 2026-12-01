VB6 `Erl` can report the last executed line number if you number the lines :   

```vb
Private Sub CalculateDivision()
On Error GoTo ErrHandler
Dim x As Integer
    
10  x = 10
20  x = x / 0  ' Runtime error 11 (Division by zero) occurs here
30  MsgBox x
    Exit Sub

ErrHandler:
    ' Displays: "Error 11 on line 20: Division by zero"
    MsgBox "Error " & Err.Number & " on line " & Erl & ": " & Err.Description
End Sub
```

reference :  
* [aivosto](https://www.aivosto.com/articles/obscure-vb.html#erl)
* [darinhiggins.VBLiner](https://darinhiggins.com/2007/05/23/visual-basic-and-line-numbers/) - application adds automatically the line numbers
* [mztools v3](https://web.archive.org/web/20150206030204/http://mztools.com/v3/download.aspx)

<img width="288" height="143" alt="2026-12-01_135310" src="https://github.com/user-attachments/assets/56c2025e-ce7b-4f01-b18b-57d404efcd39" />
