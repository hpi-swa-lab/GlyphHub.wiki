Antworten zu den [[Questions for Font Designers|[interview] Questions for Font Designers]]

**what is your current process while designing a font?**    
*do you often make drafts with pen and paper or digitally?*   
*where do you start?*   
- Es gibt keinen festen Prozess/Reihenfolge
- Projekte dauern lange (Wochen bis Monate bis Jahre) -> Technik ändert sich, Feedback ist verschieden wichtig
- Vorschau der Glyphen wichtig
- Vorschläge/Hinweise vom Tool interessant
- Es gibt keinen festen Anfang, aber folgende wurden erwähnt
         -Man kann auf voriger Font basieren (Bsp Arial)
         - Designer kann Skizzen von beliebig vielen Glyphen erstellen (selten bis nie alle)
- Alles sehr vom User abhängig
- Vollkorn:
    - nur ideen und skizzen, nie komplette von handgeschriebene fonts

**which tools do you use?**  
**how many?**  
**which tool for which step?**  
**do they interact (properly)?**   
- Zum Arbeiten nur Glyphs
- Selten Open Font Master für einzelne Veränderungen (minimal invasive Änderungen)
- Zum testen weitere (ua InDesign, ausdrucken)
- Andere Tools
    - DTL OTMaster 5 - consistency checker, design Programme die sich über Namen beschweren validieren
    - InDesign preview --> sehen, ob opentype features funktionieren etc

**do you always work alone on fonts?**  
**would you like to work in a group?**   
**do you see any problems with working in a group?**    
**what would those problems be?**   
**what benefits do you see in working as a group?**  
- arbeitet überwiegend alleine, wenn eher mit Kunden oä für Feedback
- kennt aber auch Leute, die in Gruppen arbeiten
          - Vorlage oä existiert -> mehrere Leute machen Outlines für verschiedene Glyphen
- Allgemein Design, Umsetzung und Testen trennen
- Tester hat evtl Fontdesignsoftware nicht (Anmerkungen wieder reinkriegen kann deswegen aufwendig sein)
- im aktuellen Projekt interagiert gerade GitHub und Glyphs nicht gut, UFO könnte helfen, aber dann viel import/export
- kann sich vorstellen
           - Mehrere Leute für mehrere Skripte/Gruppen (anders ist zumindest bei lateinischem oä unwahrscheinlich)
           - Skizzen zu Outlines mit mehreren Leuten (aber wahrscheinlich trotzdem jeden Glyph nur einmal erstellen, mergen schwierig)
- kann sich nicht vorstellen:
           - Mehrere Leute arbeiten am gleichen Glyph/Outlines
           - Mehrere Leute arbeiten am gleichen Schriftsystem (vorallem bei “einfachen” Systemen (Latein o.ä.))

- bsp kyrillisch: viele Regeln, Proportionen, bei denen Fehler erste einem Muttersprachler auffallen

- Kollaboration
    - PDF mit Annotation über die Buchstaben
    - GitHub + glyphs unpraktisch
    - merging ist fast unmöglich
    - an person geschickt, die sich in kyrillisch auskennt (bearbeitet und kommentiert) layer systeme als kopien, damit man den unterschied sehen kann. hat glyphen farbig markiert
    - meist mit ausdruck, dass der font-experte drauf malen kann
    - bei latein vermutlich immer nur eine person (mangel an Arbeit/Aufspaltbarkeit)
    - potentiell nach skizze zusammen innerhalb eines skripts
    - unwahrscheinlich, dass man buchstaben von mehreren personen vergleicht
    - im moment muss man dateien verschicken, die dann zusammengebaut werden

**is there anything that bothers you about your current process?**
- Keine Antwort
- Kam bei anderen Punkt auf: Verbindung GitHub-Glyphs aktuell schlecht (alles, was nicht direkt in Glyphs ist, ist tendenziell ungewollter Mehraufwand)

**do you remember when you started designing fonts?**  
**was it easy to start?**   
**would a tutorial be helpful in your opinion?**  
**what should be included in such a tutorial?**  
- Start wie Beginn eines neuen Studiums
- allgemeines Tutorial eher nicht, aber Anleitungen für einzelne Programme
- Auch Hinweise während des benutzen von Programm gut (zB gib mir ein Akzent und a, dann kannst du auch á)

**what type of fonts do you design? (latin, greek, chinese...)**
**are there differences in the process for different scripts?**
- Vor allem lateinisch, jetzt auch griechisch und kyrillisch (alle sehr ähnlich von den Anforderungen her)

**Anmerkungen zum Kerning Tool Prototyp**

- Designer haben meist eigenen Kerningtag(e)
- könnte sich kerning als separaten Schritt vorstellen, auch zB als Spiel auf Tablett
- Mehrere Größen/Einstellungen
- Kontext (aber nicht aus Text, sondern vordefiniert wie n oder so)

**Kerning**
    - verschiedene größen, nicht nur zwei sondern mindestens drei
    - rhythmus
    - grundlage bilden (z.B. Wort wo die Buchstaben vorkommen oder nnnn oder HHHH)
    - links und rechts noch weitere buchstaben bei der großen preview, ist immer eine frage, ob es zu anderen gut passt

**Anmerkungen zu unserer Prozessidee**

- Feedback auch bei Skizzen?
- Schriften basierned auf anderen Schriften (zB Arial, Skizzen allgemeiner fassen)
- (Variable Fonts und) Open Type Features beachten!
          - (GlyphPos)
          - Zeichenersetzung (Gsub)
          - Case (damit z.b. eckige Klammern sich an Groß-/Kleinbuchstaben anpassen)
          - Ligaturen (~4 Arten)
          - Zahlen (Brüche etc)
          - Lokalisierung
          - Kapitälchen
          - -> meistes ist automatisiert (es sei denn, man will was neues ausprobieren oder Spezialfälle)
- notizen im programm selbst
- required ligatures
- aalt (all alternates)
- lcol (locale feature) (in glyphs via suffixes .lcolBGR)
- features werden automatisch per suffixes generiert (nice names)
- Nicht eindeutig, welche Glyphen für eine Sprache/System benötigt werden, aber man kann Basisempfehlung machen
