# _MouseClick(object sender, MouseEventArgs e)

Dieses Event wird ausgelöst, sobald ein Benutzer mit der Maus auf die Oberfläche unseres Programms klickt. 

Durch das kleine e können wir, genau wie z.B. beim Paint()-Event, auf verschiedene Eigenschaften des Maus-Klicks zugreifen. Ein typisches Beispiel wäre e.X oder e.Y, wodurch wir die Position des Klick-Events erhalten.

Der folgende Code fragt den X-Wert eines Mausklicks ab und gibt ihn anschließend in einer Message-Box aus. 

```cs
private void FrmRechteck_MouseClick(object sender, MouseEventArgs e) 
{
	Point klickPunkt = new Point(e.X, e.Y);
	Point klickPunkt2 = e.Location; //identisches Ergebnis zur Zeile oberhalb.

	MessageBox.Show("X-Wert: " + klickPunkt.X.ToString()); 
}
```

Aus dem Click-Event heraus können wir das Paint-Event mit `Refresh()` auslösen.