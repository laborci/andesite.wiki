# Module

Modulok konfigurálható singleton objektumok, amiket a rendszer használ. Te is írhatsz, sőt írni is fogsz modulokat!

## Modul konfiguráció

A modulok viselkedését a konfiguráción `/etc/ini` keresztül tudod definiálni. Minden modul saját konfigurációval rendelkezik.

### Alias

A modulokat alapesetben a modul osztály teljes nevével kell hivatkozni. De mivel ez kényelmetlen, ezért saját nevet is adhatsz a moduljaidnak. Ezt az `etc/ini/module/aliases.yml` fájlban teheted meg. A kulcs az alias neve, az érték a modul osztály.

```yaml
# példa:
debug: Application\Module\Debug
alert: Application\Module\Alert
```

### Modul betöltés

A modulokat betöltését három helyen határozhatod meg.

#### Startup

`etc/ini/module/startup-modules.yml`

A startup modulok a rendszer alapvető inicializálása után azonnal betöltődnek. Tipikusan a Debug és hibakezelő modulokat érdemes itt betölteni, hogy a további modulbetöltések már felügyelet alatt történjenek.

#### Base

`etc/ini/module/base-modules.yml`

A base modulok mindig betöltésre kerülnek, függetlenül attól, hogy melyik mission fut. Tipikusan adatbázis és ghost modulok kerülnek ide.

#### Mission