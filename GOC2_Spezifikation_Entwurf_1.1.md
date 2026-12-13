# GOC2 – Verbindliche Sprach- und Projekt-Spezifikation

**Status:** Konsolidierter, bisher beschlossener *Sprachentwurf*, Revision 1.1 (fiktiv, noch nicht implementiert).  
**Zweck:** Diese Datei ist eigenständig verwendbar, um konsistente GOC2-Pseudoprogramme, Dokumentation oder Implementierungspläne zu erstellen.  
**Geltungsbereich:** Klassisches PC/GEOS-C mit GOC1/Watcom/Glue als Zielsystem; keine Änderung der GEOS-Runtime oder der bestehenden ABI.

## 1. Leitprinzip

GOC2 ist ein optionaler Projekt-Precompiler, der übersichtlichen, klassenorientierten Quellcode in **klassisches GOC1** übersetzt. Es verändert weder das GEOS-Objektmodell noch die Semantik von Messages, Methoden, Handles, Objektblöcken, Ressourcen oder dem Linker. GOC1-Projekte bleiben unverändert nutzbar.

- **Eine explizite `.goh` pro Klasse** beschreibt den verbindlichen Klassenschnittstellenvertrag.
- **Beliebig viele `.goc`-Dateien pro Klasse** implementieren Methoden und interne Helper.
- **`.goui`** enthält C-GOC-UI-Objekt- und Ressourcenbeschreibungen, getrennt vom Programmcode.
- **`.gp`** bleibt das klassische GEOS-Geode-Konfigurationsformat.
- **`@new Klasse`** erzeugt im Objektblock von `self`; **`@new Klasse in block`** erlaubt die explizite Wahl des Zielblocks.
- Der GOC2-Build erzeugt **genau ein internes Klassenmodul je definierter Klasse**, das allein die `ClassStruct` und Methodenregistrierung verantwortet.
- Es gibt **keine versteckte Dateinamenskonvention** zur Zuordnung von Klassendeklaration, Implementierung und Klassenstruktur.

## 2. Projektlayout und Quellenzuordnung

Beispiel:

```text
HelloBoard/
  helloProcess.goh
  helloCanvas.goh
  helloTile.goh
  process.goc
  canvas.goc
  canvasHelpers.goc
  tile.goc
  tileDraw.goc
  tileInput.goc
  interface.goui
  hello.gp
```

Die GOC2-Projektanalyse bekommt die beteiligten Dateien über die **explizite Build-Konfiguration**. Dateien müssen nicht gleich heißen. In einer `.goc` dürfen mehrere Klassen wieder geöffnet werden; eine Klasse darf über viele `.goc` verteilt sein. Pro Klasse existiert genau eine vollständige Deklaration in einer `.goh`.

## 3. `.goh`: verbindlicher Klassenvertrag

Eine `.goh` enthält **genau eine vollständige Klassendefinition** mit Oberklasse, bisherigen Klassenattributen, Instanzdaten, neuen Messages und ggf. GEOS-spezifischen Klassenelementen. Beispiel:

```c
@include <stdapp.goh>

@class HelloTileClass, VisClass;
    @instance byte HTI_selected = FALSE;
    @message void MSG_HELLO_TILE_RESET(void);
    @message void MSG_HELLO_TILE_SET_SELECTED(Boolean selected);
@endc;
```

- Klassenattribute wie `master`, `variant` und `neverSaved` stehen in der vollständigen `@class`-Deklaration; GOC2 verteilt sie intern nach den Anforderungen von GOC1 auf `@class` bzw. `@classdecl`.
- Die `.goh` enthält **keine Methodenkörper** und **keine internen Helper**.
- Neue Messages werden mit `@message` und der **vollständigen GOC-kompatiblen Signatur** deklariert, einschließlich erforderlicher Register-/Stack- und Rückgabekonventionen.
- Message-IDs werden durch die **Reihenfolge der `@message`-Deklarationen innerhalb dieser Klasse** im Rahmen der GOC1-Klassenhierarchie bestimmt.
- Eine `.goh` kann normale `@include`-Abhängigkeiten besitzen; GOC2 erzeugt die übrigen internen Deklarationen für die Module.

**ABI-Regel:** Nach Veröffentlichung neue Messages **nur hinten anhängen**. Bestehende Messages nicht umsortieren, zwischenschieben, löschen oder ihre Signaturen/Aufrufkonventionen inkompatibel verändern. Nicht mehr verwendete Messages bleiben als Deklaration bestehen (ggf. Kommentar `deprecated`); eine gesonderte `@reserved`-Syntax wurde **nicht** beschlossen. Auch Oberklasse, Master-Level und Segment-/Klassensymbole können ABI-relevant sein; ein Klassen-Rename ist nicht automatisch binärkompatibel.

**Keine Lockfiles, Slots oder gesonderten ID-Tabellen.** Die `.goh` ist die einzige Quelle der Message-Reihenfolge. Die Position eines `@method`-Handlers hat keinerlei Einfluss auf IDs.

## 4. `.goc`: Klasse wieder öffnen, Methoden implementieren

Die zu implementierende Klasse wird per `@class Klassenname;` wieder geöffnet. Innerhalb des Blocks stehen Implementierungen für **bereits in der `.goh` oder einer Oberklasse deklarierte** Messages:

```c
@class HelloTileClass;

    @method MSG_HELLO_TILE_RESET
    {
        @self->HTI_selected = FALSE;
    }

    @method MSG_META_INITIALIZE
    {
        @callsuper();
    }

@endc;
```

- Die Kurzform **`@class Name;`** öffnet die existierende Klasse, definiert keine neue `ClassStruct`.
- Die Kurzform **`@method MSG_NAME { ... }`** implementiert die vorhandene Message; GOC2 kennt ihre Signatur aus dem Klassenvertrag/der Vererbung.
- Ein zusätzlicher `@override`-Marker ist **nicht vorgesehen**: Ob eine Message geerbt ist, ist bekannt und wird automatisch geprüft.
- Methoden können beliebig geordnet, aufgeteilt und zwischen `.goc`-Dateien verschoben werden.
- Eine Message erhält nicht dadurch eine neue ID, dass ihr Handler ergänzt wird. **Nur die Deklaration in der `.goh` vergibt eine neue ID.**
- Eine Message kann deklariert sein, ohne einen lokalen Handler zu besitzen.
- Doppelte Handler für dieselbe Klasse/Message, unbekannte Messages und fehlerhafte Zuordnungen sind Compilerfehler.

**Wichtig:** Die früher diskutierte Syntax `@method void MSG_NEU(...) { ... }` als *gleichzeitige* Message-Deklaration wurde zugunsten des expliziten `.goh`-Vertrags **nicht in die finale Standardsyntax übernommen**.

## 5. Klasseninterne Helper

GOC2 definiert `@helper` innerhalb eines in `.goc` geöffneten Klassenblocks:

```c
@class HelloTileClass;

    @helper Boolean IsSelected(void)
    {
        return @self->HTI_selected != FALSE;
    }

    @helper void ToggleSelected(void)
    {
        @self->HTI_selected = !@self->HTI_selected;
    }

@endc;
```

- Ein `@helper` ist **eine direkt aufgerufene C-Funktion mit implizit übergebenem Objektkontext**, **keine GEOS-Message** und hat **keine Message-ID**.
- **Verbindliche Sichtbarkeitsregel:** Jeder `@helper`, der innerhalb von `@class Klassenname; ... @endc;` definiert wird, ist **für alle `.goc`-Implementierungsmodule derselben Klasse sichtbar**, unabhängig davon, in welcher Datei seine Definition steht oder in welcher Reihenfolge die Dateien gebaut werden.
- **Keine manuelle Deklaration:** Klasseninterne Helper stehen **nicht** in der öffentlichen `.goh`; Programmierer müssen weder Prototypen noch `extern`-Deklarationen schreiben.
- **Automatische Auflösung:** GOC2 erfasst Helper in der projektweiten Analyse, prüft Namen und Signaturen und erzeugt die benötigten **privaten, generierten C-Deklarationen** sowie segmentgerechte Funktionsverweise. Bei modulübergreifender Verwendung darf der generierte Helper nicht als dateilokale `static`-Funktion behandelt werden.
- **Kapselung:** Ein Helper ist nur im Kontext seiner eigenen Klasse aufrufbar; andere Klassen können ihn nicht über `@call` verwenden. Eine doppelte Helper-Definition derselben Klasse ist ein Compilerfehler.
- Instanzdaten werden ausdrücklich über **`@self->Feld`** angesprochen.
- Globale und `static` C-Funktionen bleiben normale C-Funktionen ohne impliziten Objektkontext.
- Code-Segment-Zugehörigkeit richtet sich nach dem jeweiligen Implementierungsmodul, nicht nach der Zugehörigkeit zu einer Klasse oder deren `ClassStruct`.
- Für `near`/`far`/`based`, bewegliche Objektdaten und Process-Klassen muss GOC2 den korrekten Objektkontext transportieren. Keine neue Runtime- oder Speichergarantie.

**Verbindliches Beispiel: Aufruf über Dateigrenzen hinweg, ohne Eintrag in der `.goh`**

`tileState.goc`:

```c
@class HelloTileClass;
    @helper Boolean IsSelected(void)
    {
        return @self->HTI_selected != FALSE;
    }
@endc;
```

`tileDraw.goc`:

```c
@class HelloTileClass;
    @method MSG_VIS_DRAW
    {
        if (@call IsSelected()) {  // Helper aus tileState.goc
            /* markierte Darstellung zeichnen */
        }
    }
@endc;
```

Die `.goh` deklariert hier nur die Klasse, ihre Instanzdaten und die öffentlichen Messages. **Die Möglichkeit, `IsSelected()` über Modulgrenzen aufzurufen, ergibt sich allein aus der Klassenzugehörigkeit und der GOC2-Projektanalyse.**

## 6. Einheitliche Aufrufsyntax: `@call`, `@send`, `self`

**Verbindliche Regel: Fehlt eine explizite Objektreferenz, ist `self` das Ziel.**

| Syntax | Bedeutung |
|---|---|
| `@call MSG_FOO(...)` | Synchroner GEOS-Message-Aufruf an `self` |
| `@call object::MSG_FOO(...)` | Synchroner GEOS-Message-Aufruf an `object` |
| `@send MSG_FOO(...)` | Asynchroner GEOS-Message-Versand an `self` |
| `@send object::MSG_FOO(...)` | Asynchroner GEOS-Message-Versand an `object` |
| `@call Helper(...)` | Direkter klasseninterner C-Helper-Aufruf mit `self`-Kontext |
| `PlainCFunction(...)` | Gewöhnlicher C-Aufruf, ohne implizites `self` |
| `@self->Feld` | Zugriff auf Instanzdaten |
| `@callsuper()` | Bestehende GEOS-Oberklassenmethode aufrufen |

- `@call` erkennt anhand der Symbole, ob `MSG_FOO` eine Message oder `Helper` ein Helper ist. Unbekannte oder mehrdeutige Namen sind Fehler.
- **`@send` ist ausschließlich für Messages erlaubt.** `@send Helper(...)` ist ein Fehler.
- Klasseninterne Helper können **nur auf dem aktuellen Objekt** aufgerufen werden. `@call other::Helper()` ist **nicht vorgesehen**: kein heimlicher Objektwechsel, kein Message-Dispatch.
- Die zuvor erörterte Schreibweise `@self::Helper(...)` ist **durch `@call Helper(...)` ersetzt**.
- Das GOC1-übliche explizite `self::` kann ggf. für Altcode akzeptiert werden, ist jedoch **nicht die kanonische GOC2-Schreibweise**.
- `@call` und `@send` müssen ihre bestehenden GEOS-Unterschiede bei Synchronizität, Dispatch und Thread-/Queue-Semantik bewahren.

Beispiel:

```c
@call ToggleSelected();
@call MSG_VIS_REDRAW_ENTIRE_OBJECT();
@call anotherTile::MSG_HELLO_TILE_RESET();
@send HelloCanvas::MSG_HELLO_CANVAS_ADD();
word value = PlainCFunction();
```

## 7. Dynamische Instanziierung: `@new`, optional mit `in`

**Verbindliche Standardregel:** Ohne `in` wird das neue Objekt im **Objektblock des aktuellen Objekts (`self` bzw. `oself`)** angelegt. Der häufigste Anwendungsfall benötigt deshalb keine Block-Variable:

```c
// Kurzform: Zielblock implizit aus dem aktuellen Objektkontext
optr child = @new HelloTileClass;

// Langform: explizit bestimmter Zielblock
optr otherChild = @new HelloTileClass in targetBlock;
```

- **`@new Klassenname`** legt ein klassisches GEOS-Objekt im Block von `oself` an und liefert einen `optr`.
- **`@new Klassenname in Blockausdruck`** legt es im ausdrücklich angegebenen Objektblock an und liefert ebenfalls einen `optr`.
- Beide Formen nutzen **nur die bestehende GEOS-Objektverwaltung**. Keine zusätzlichen Konstruktoren, keine Änderung des Objektmodells.
- GOC2 wertet einen ausdrücklich übergebenen Blockausdruck **genau einmal** aus.
- **Ohne gültigen aktuellen Objektkontext ist die Kurzform ein Compilerfehler.** Insbesondere darf GOC2 bei Process-Klassen nicht stillschweigend einen Objektblock erfinden; dort ist die Kurzform nur zulässig, wenn der Block des aktuellen `oself` für diesen Kontext tatsächlich gültig und eindeutig verwendbar ist. Andernfalls muss `in Blockausdruck` verwendet werden.
- Die neue Instanz wird **nicht automatisch** mit einem Vis- oder Gen-Baum verbunden. `MSG_VIS_ADD_CHILD` und sonstige Initialisierung bleiben explizit.
- Die gültigen Zielblocktypen sowie Handle-/LMem-/Lebensdauerregeln bleiben unverändert. Ob der Block für `ObjInstantiate` geeignet ist, muss nach den bestehenden GEOS-Regeln beurteilt werden.

**Sinngemäße Übersetzung der Kurzform** (nur im gültigen Objektkontext):

```c
MemHandle block = OptrToHandle(oself);
optr child = ConstructOptr(
    block,
    ObjInstantiate(block, &HelloTileClass)
);
```

**Sinngemäße Übersetzung der Langform:** GOC2 ermittelt den Wert von `targetBlock` einmalig und übergibt denselben Blockhandle an `ObjInstantiate` und `ConstructOptr`. Bei einem Ausdruck mit Seiteneffekten wird deshalb ein temporärer Handle verwendet.

## 8. Benutzeroberfläche: `.goui`, UIC/ESP, `.gp`

`.goui` enthält die **bestehende GOC-Objekt- und Ressourcen-Syntax**: `@start`, `@object`, `@visMoniker`, `@end`, einschließlich üblicher Instanzdaten, Hints und Objektverweise. Es ist eine getrennte Ressourcendatei für C-basierte Anwendungen, **keine neue UI-Sprache**.

```c
@start Interface;
@object GenTriggerClass AddButton = {
    GI_visMoniker = "Add Hello";
    GTI_destination = process;
    GTI_actionMsg = MSG_HELLO_ADD;
}
@end Interface;
```

- `.gp` enthält weiter unverändert `name`, `type`, `class`, `appobj`, `library` und `resource`-Deklarationen.
- GOC2 erzeugt benötigte modulübergreifende Deklarationen/Objektreferenzen und kann statisch erkennbare ungültige Message-Ziele diagnostizieren.
- **`.ui`/`.uih` und UIC/ESP bleiben erhalten** und dürfen weiterhin in denselben GEOS-Anwendungen verwendet werden.
- Eine automatische Generierung von `.uih` aus GOC2-Klassen ist **nicht Voraussetzung für Version 1**; dafür ist zusätzliche Layout-/Symbolprüfung erforderlich.

## 9. Automatische Klassenmodule und Kompilierung

GOC2 erzeugt **für jede in einer `.goh` vollständig deklarierte Klasse genau ein internes Klassenmodul**. Kein vom Entwickler bestimmtes `.goc`-Besitzermodul, kein `@classdecl` im Quellcode, keine versteckte Zuordnung durch Dateinamen.

Beispiel für ein **automatisch erzeugtes** Modul (GOC1, sinngemäß):

```c
@include "helloTile.goh"
@classdecl HelloTileClass;
@extern method HelloTileClass, MSG_VIS_DRAW;
@extern method HelloTileClass, MSG_META_START_SELECT;
```

GOC2 verarbeitet die eigentlichen Implementierungsdateien für den bestehenden GOC1 entsprechend als externe Methodendefinitionen. Die Methode selbst lebt im Code-Segment ihres Quellmoduls; `ClassStruct` und Methodentabelle im dafür korrekt platzierten generierten Klassenmodul. Das kann Modul-/Segmentgrenzen einschließen.

**Pipeline:**

```text
Explizit registrierte .goh + .goc + .goui
  → GOC2-Projektanalyse (Klassen, Vererbung, Messages, Helper, Methoden, Ressourcen)
  → Generierte Klassenmodule, interne Header, klassische GOC1-Module, Dependencies
  → bestehender GOC1
  → Watcom C / passende bestehende Ressourcenschritte
  → Glue
  → .geo
```

- GOC2 wird **projektweise opt-in** aktiviert, GOC1 bleibt verfügbar.
- Ein `GOC = goc2` kann die gewünschte Auswahl ausdrücken, **reicht aber allein nicht**: Der Build muss die projektweite Voranalyse vor parallelen Übersetzungen erzwingen.
- Die konkreten Make-/Manifest-Variablennamen sind **noch nicht endgültig festgelegt**. Es muss jedoch eine **explizite Quelle-/Modulliste** geben; keine Dateinamens-Magie.
- Generierte Dateien gehören **in den Build-Baum**, nicht neben handgeschriebene Quellen. Sie werden nicht versioniert.
- GOC2 muss die realen GOC1-CLI-Modi, EC/NC-Builds, Include-Pfade, Dependency-Erzeugung und paralleles `pmake` berücksichtigen.
- Generierung muss reproduzierbar und unabhängig von Dateisuch-/Build-Reihenfolgen sein.

## 10. Prüfungen und ABI-Garantien

Mindestens diagnostizieren:

1. Fehlende oder mehrfache vollständige Klassendeklaration.
2. Unbekannte Klassen oder Oberklassen; widersprüchliche Klassenattribute.
3. Doppelte Methodendefinition oder unbekannte/geerbte Message.
4. Falsche Message-Signatur oder ABI-inkompatible Aufrufkonvention, soweit statisch erkennbar.
5. Ungültige `@call`-/`@send`-Ziele; `@send` auf Helper verboten; doppelte Helper-Definitionen oder Helper-Aufrufe aus fremden Klassen verboten.
6. Ungültiger `@self->`-Feldzugriff oder Helper ohne zulässigen Objektkontext.
7. Falscher `@new`-Klassentyp, ungültiger impliziter `self`-Kontext bei `@new Klasse` beziehungsweise unzulässiger expliziter Zielblock, soweit statisch erkennbar.
8. Problematische Message-IDs/Klassenbereich-Kollisionen und bekannte unzulässige Ressourcenzuordnungen.

**Grenzen:** GOC2 kann nicht sämtliche ABI-Brüche durch Klassenumbenennung, Strukturänderungen, Bibliotheks-Protokollwechsel, fremde Client-Binaries oder die Laufzeitgültigkeit beweglicher Zeiger automatisch verhindern. Stabile Message-Reihenfolge ist notwendig, aber **nicht hinreichend** für vollständige Binärkompatibilität.

## 11. Zusammenhängendes fiktives Mini-Programm

Die folgenden Dateien bilden einen **Syntax-Referenzfall**, keine bereits lauffähige Anwendung. Darstellungs- und Lebenszyklusdetails sind bewusst reduziert.

### `helloProcess.goh`

```c
@include <stdapp.goh>
@class HelloProcessClass, GenProcessClass, neverSaved;
    @message void MSG_HELLO_ADD(void);
    @message void MSG_HELLO_ABOUT(void);
@endc;
```

### `helloCanvas.goh`

```c
@include <stdapp.goh>
@class HelloCanvasClass, VisContentClass;
    @message void MSG_HELLO_CANVAS_ADD(void);
@endc;
```

### `helloTile.goh`

```c
@include <stdapp.goh>
@class HelloTileClass, VisClass;
    @instance byte HTI_selected = FALSE;
    @message void MSG_HELLO_TILE_RESET(void);
@endc;
```

### `process.goc`

```c
@class HelloProcessClass;
    @helper void ShowAbout(void)
    {
        @call AboutDialog::MSG_GEN_INTERACTION_INITIATE();
    }

    @method MSG_HELLO_ADD
    {
        @send HelloCanvas::MSG_HELLO_CANVAS_ADD();
    }

    @method MSG_HELLO_ABOUT
    {
        @call ShowAbout();
    }
@endc;
```

### `canvasHelpers.goc`

```c
@class HelloCanvasClass;
    @helper optr CreateTile(void)
    {
        // Standardmäßig im Objektblock dieses HelloCanvas erzeugen
        return @new HelloTileClass;
    }

    @helper void InvalidateLayout(void)
    {
        @call MSG_VIS_MARK_INVALID(
            VOF_GEOMETRY_INVALID | VOF_IMAGE_INVALID,
            VUM_DELAYED_VIA_APP_QUEUE);
    }
@endc;
```

### `canvas.goc`

```c
@class HelloCanvasClass;
    @method MSG_VIS_OPEN
    {
        @callsuper();
        @call MSG_HELLO_CANVAS_ADD();
    }

    @method MSG_HELLO_CANVAS_ADD
    {
        optr child = @call CreateTile();   // Helper aus anderem .goc
        @call child::MSG_VIS_SET_ATTRS(
            VA_DRAWABLE, 0, VUM_DELAYED_VIA_APP_QUEUE);
        @call MSG_VIS_ADD_CHILD(child, CCO_LAST);
        @call child::MSG_VIS_SET_SIZE(180, 36);
        @call InvalidateLayout();
    }
@endc;
```

### `tile.goc`

```c
@class HelloTileClass;
    @helper Boolean IsSelected(void)
    {
        return @self->HTI_selected != FALSE;
    }

    @helper void ToggleSelected(void)
    {
        @self->HTI_selected = !@self->HTI_selected;
    }

    @method MSG_HELLO_TILE_RESET
    {
        @self->HTI_selected = FALSE;
        @call MSG_VIS_REDRAW_ENTIRE_OBJECT();
    }

    @method MSG_META_START_SELECT
    {
        @call ToggleSelected();
        @call MSG_VIS_REDRAW_ENTIRE_OBJECT();
        retVal->flags = MRF_PROCESSED;
    }
@endc;
```

### `tileDraw.goc`

```c
static byte HelloTextColor(Boolean selected)
{
    return selected ? C_WHITE : C_BLACK;
}

@class HelloTileClass;
    @method MSG_VIS_DRAW
    {
        byte color = HelloTextColor(@call IsSelected());
        GrSetTextColor(gstate, CF_INDEX, color, 0, 0);
        GrDrawText(gstate, @self->VI_bounds.R_left + 8,
                   @self->VI_bounds.R_top + 24, "Hello, World!", 0);
    }
@endc;
```

### `interface.goui`

```c
@start AppResource;
@object GenApplicationClass HelloApp = {
    GI_visMoniker = list { @AppMoniker };
    GI_comp = @HelloPrimary;
}
@visMoniker AppMoniker = "HelloBoard";
@end AppResource;

@start Interface;
@object GenPrimaryClass HelloPrimary = {
    GI_comp = @AddButton, @AboutButton, @HelloView;
}
@object GenTriggerClass AddButton = {
    GI_visMoniker = "Add Hello";
    GTI_destination = process;
    GTI_actionMsg = MSG_HELLO_ADD;
}
@object GenTriggerClass AboutButton = {
    GI_visMoniker = "About";
    GTI_destination = process;
    GTI_actionMsg = MSG_HELLO_ABOUT;
}
@object GenViewClass HelloView = {
    GVI_content = HelloCanvas;
    GVI_horizAttrs = @default | GVDA_SCROLLABLE;
    GVI_vertAttrs = @default | GVDA_SCROLLABLE;
    GVI_docBounds = { 0, 0, 1000, 1000 };
}
@end Interface;

@start ContentResource;
@object HelloCanvasClass HelloCanvas = {
    VCNI_attrs = @default | VCNA_SAME_WIDTH_AS_VIEW;
    VCI_geoAttrs = VCGA_ALLOW_CHILDREN_TO_WRAP;
}
@end ContentResource;

@start DialogResource;
@object GenInteractionClass AboutDialog = {
    GI_visMoniker = "About HelloBoard";
    GI_comp = @AboutText;
    GII_type = GIT_PROPERTIES;
    GII_visibility = GIV_DIALOG;
    GII_attrs = @default | GIA_MODAL | GIA_NOT_USER_INITIATABLE;
}
@object GenGlyphClass AboutText = {
    GI_visMoniker = "HelloBoard – powered by GOC2";
}
@end DialogResource;
```

### `hello.gp`

```text
name hello.app
longname "GOC2 HelloBoard"
type appl, process, single
tokenchars "HELO"
tokenid 8
class HelloProcessClass
appobj HelloApp
heapspace 3000
library geos
library ui
resource AppResource ui-object
resource Interface ui-object
resource ContentResource object
resource DialogResource ui-object
```

## 12. Bewusst **nicht** Teil der finalen Syntax

- Kein `@implement`, kein vom Programmierer zu schreibendes `@classdecl` oder `@extern method`.
- Keine versteckte Bindung von `MyClass.goh` an `MyClass.goc` über den Dateinamen.
- Keine generierten *öffentlichen* `.goh` als Ersatz für die vom Programmierer gepflegte Klassenschnittstelle.
- Keine Lockfiles, `@slot(n)`, `@reserved`, `renamedFrom` oder zusätzlichen Message-ID-Verwaltungsbefehle.
- Kein `@override`.
- Keine Pflicht, vor `@new Klasse` erst `OptrToHandle(oself)` auszurechnen; `in` ist ausdrücklich optional.
- Kein `@self::Helper()` als Standardsyntax (durch `@call Helper()` ersetzt).
- Keine gleichzeitige neue Message-Deklaration durch `@method void MSG_X(...) { ... }` als Standard; neue Messages stehen verbindlich in `.goh`.
- Keine neue C-ABI, GEOS-Runtime, Speicherverwaltung, UI-Sprache oder Änderungen an bestehenden `@call`-/`@send`-Laufzeitsemantiken.

## 13. Noch technische Realisierungsfragen, **keine** neue Sprachentscheidung

- Exakte C-Lowering-Regeln und Objektkontext-ABI für `@helper` (Process-/Master-/Variant-Klassen, `pself`/`oself`/`sself`, `near`/`far`/`based`, Segmentgrenzen).
- Verifikation, in welchen Process-/Sonderkontexten die `@new`-Kurzform mit `OptrToHandle(oself)` zulässig ist; bei fehlendem eindeutig gültigem Objektblock bleibt `in` verpflichtend.
- Korrekte Unterbringung generierter `ClassStruct`-Module in den GEOS-Resources und deren Glue-Einbindung.
- Präzises Manifest-/Makefile-Format für GOC2-Projektanalyse, Include-Abhängigkeiten, paralleles `pmake` und EC/NC.
- Exakte Transpiler-Regeln für `.goui`-Objektverweise und Zusammenführung mit UIC/ESP-Modulen.
- Validierungsgrenzen für automatische ABI- und Laufzeit-Speichersicherheitsprüfungen.

## 14. Anweisung für künftige Beispielgeneratoren

> Generiere **fiktiven GOC2-Pseudocode gemäß dieser Spezifikation**. Zeige für jede neue Klasse genau eine explizite `.goh` mit `@class Klasse, Oberklasse;`, Instanzdaten und neuen `@message`-Deklarationen in stabiler Reihenfolge. Implementiere in beliebigen `.goc`-Dateien durch `@class Klasse; ... @method MSG_NAME { ... } ... @endc;`. Klasseninterne Funktionen verwenden `@helper` und werden mit `@call Helper(...)` auf `self` aufgerufen; sie sind über alle `.goc`-Dateien derselben Klasse hinweg sichtbar, ohne Deklaration in der öffentlichen `.goh`, weil GOC2 private Prototypen und Verweise generiert. `@call MSG_NAME(...)` und `@send MSG_NAME(...)` adressieren implizit `self`; `@call object::MSG_NAME(...)` und `@send object::MSG_NAME(...)` ein ausdrücklich benanntes Objekt. Zugriff auf Instanzdaten: `@self->Feld`. Neue Objekte: **standardmäßig `optr x = @new Klasse;`** im aktuellen `oself`-Objektblock; optional `optr x = @new Klasse in block;` für einen ausdrücklich angegebenen Zielblock. Die Kurzform ist ohne gültigen Objektkontext verboten. UI in `.goui` mit klassischer `@start`/`@object`/`@end`-Syntax; `.gp` bleibt klassisch. **Niemals** manuelle `@classdecl`, `@extern method`, `@implement`, Lockfiles oder Slot-IDs in Benutzerquelltext erfinden. Die `ClassStruct`-Module werden automatisch pro Klasse generiert. Kennzeichne Pseudocode ehrlich als Entwurf, nicht als bereits kompilierbaren GOC1-/GOC2-Code.


## Änderungsstand

- **Revision 1.1:** `@new Klasse` verwendet standardmäßig den Objektblock von `self` (`oself`). `in Blockausdruck` ist optional und wählt einen anderen Block. Fehler bei fehlendem gültigem Objektkontext; Mini-Programm und Generatoranweisung angepasst.
