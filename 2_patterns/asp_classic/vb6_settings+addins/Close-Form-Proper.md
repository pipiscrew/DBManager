> [!TIP]  
> Set URFormName = Nothing (clears the global reference pointer)



# when parent calls the form as modeless 
```vb
URFormName.Show

'generic way on 'BACK' button unload with
Unload Me
Set URFormName = Nothing
Exit Sub
```

# when parent calls the form as modal, it just needs
```vb
URFormName.Show vbModal
Set URFormName = Nothing
```

# when parent instantiate the form and show it modeless -  :
```vb
' Declare the URFormName WithEvents
Private WithEvents m_URFormName As URFormName

Private Sub cmdOpenURFormName_Click()
    If m_URFormName Is Nothing Then
        Set m_URFormName = New URFormName
    End If
    m_URFormName.Show
End Sub

Private Sub m_URFormName_FormClosed()
    Set m_URFormName = Nothing
End Sub

'--

' At the top of URFormName
Public Event FormClosed()

Private Sub Form_Unload(Cancel As Integer)
    ' Notify the parent form that URFormName is closing
    RaiseEvent FormClosed
End Sub
```