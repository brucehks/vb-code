# vb-code
vb code 

```sql
Public Class Form1
    Private Sub Form1_Load(sender As Object, e As EventArgs) Handles MyBase.Load

    End Sub

    Private Sub AddLoansToolStripMenuItem_Click(sender As Object, e As EventArgs) Handles AddLoansToolStripMenuItem.Click
        Dim objadd As New Frmadd
        objadd.MdiParent = Me
        objadd.Show()
    End Sub

    Private Sub ViewEditLoansToolStripMenuItem_Click(sender As Object, e As EventArgs) Handles ViewEditLoansToolStripMenuItem.Click
        Dim objdisplay As New FrmDisplay
        objdisplay.MdiParent = Me
        objdisplay.Show()
    End Sub

    Private Sub ExitToolStripMenuItem_Click(sender As Object, e As EventArgs) Handles ExitToolStripMenuItem.Click
        If MessageBox.Show("Do you want to exit?", "Exit", MessageBoxButtons.YesNo, MessageBoxIcon.Question) = Windows.Forms.DialogResult.Yes Then
            Application.Exit()
        End If
    End Sub
End Class

```

```sql

    Private Sub AddFormToolStripMenuItem_Click(sender As Object, e As EventArgs) Handles AddFormToolStripMenuItem.Click
        Dim objadd As New Frmadd
        objadd.MdiParent = Me
        objadd.Show()
    End Sub

    Private Sub ViewFormToolStripMenuItem_Click(sender As Object, e As EventArgs) Handles ViewFormToolStripMenuItem.Click
        Dim objview As New Frmview
        objview.MdiParent = Me
        objview.Show()
    End Sub

    Private Sub ExitToolStripMenuItem_Click(sender As Object, e As EventArgs) Handles ExitToolStripMenuItem.Click
        If MessageBox.Show("Do you want to exit?", "Exit bro you forreal?", MessageBoxButtons.YesNo, MessageBoxIcon.Question) = Windows.Forms.DialogResult.Yes Then
            Application.Exit()
        End If
    End Sub
End Class

```
