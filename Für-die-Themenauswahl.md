**Für die Themenauswahl**

Im Brief Wrapper muss bei einem Klick auf das Thema die klasse themenmakierung-active hinzugefügt werden.
Zeile 135
`<div className="detail-ansicht themenmakierung-active">
`

In der Briefdatei z.b. 1.js muss bei der Auswahl eines themas die class active zu allen divs mit dem jeweiligen Thema hinzugefügt werden. 
d.h.
```

<div className"religion">
CONTENT
</div>

Wird zu --> 
<div className"religion active">
CONTENT
</div>

```

