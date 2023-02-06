U ovom poglavlju biti će objašnjene upute za podešavanje razvojne i produkcijske okoline za developere te opisana integracija i točkama spajanja ovog programskog rješenja sa ostalima timovima.

# Sadržaj 

* [1. Upute za podešavanje razvojne i produkcijske okoline](#1-upute-za-podešavanje-razvojne-i-produkcijske-okoline)
* [2. Integracija](#2-integracija)

# 1. Upute za podešavanje razvojne i produkcijske okoline

Kako bi nakon preuzimanja projekt mogli pokrenuti u svojoj razvojnoj okolini potrebno je otvoriti projekt "OmegaApp.csproj". 

No, ako želite koristiti sve mogućnosti koje smo koristili prilikom izrade ove aplikacije, morate instalirati jedan dodatan paket za ikone, na sljedeći način. 
Na izbornoj traci odaberemo *Tools* kliknemo na opciju *NuGet package manager* i odaberemo *Manage NuGet extensions for this solution...*. U otvorenom prozoru kliknemo na *Browse* i pretražujemo za **FontAwesome.Sharp** i instaliramo.

# 2. Integracija

Naš tim, između ostalog, bio je zadužen za spajanje svih poslovnih projekata u jedan konačni funkcionalni projekt. Prvo smo započeli tako što smo napravili jednu bazičnu aplikaciju u koju smo mogli dodavati ostale dijelove aplikacije za koje su bili zaduženi drugi timovi na ovom projektu. Potom smo morali dodati reference svih ostalih dijelova projekta u naš projekt. Budući da je svaki tim radio sa drugačijim NuGet paketima, morali smo instalirati sve potrebne NuGet dodatke kako bismo mogli ubaciti ostatak. Zatim smo imali probleme sa razlikama u pozivanju metoda koje smo riješili pomoću prilagodbe naših metoda koje su radile s parametrima iz ostalih dijelova projekta. Cjelokupan dizajn konačne aplikacije baziran je na našoj ideji, stoga smo prilagođavali dizajn ostalih dijelova aplikacije kako bismo na projektu postigli određenu istovjetnost. 
Isto tako, izradili smo jednu roditeljsku "parent" formu na kojoj se nalaze određeni gumbi za otvaranje drugih formi. Preostale forme, "child" forme, otvaraju se preko panela u roditeljskoj formi. 
Verzioniziranje koda ostalih timova obavljeno je pomoću sustava GitHub.