. Documentul SRS (Software Requirements Specification)
Documentul SRS respectă structura standard în 7 secțiuni, numerotate mai jos 3.1–3.7:
Nr.	Secțiune	Conținut	Capitol
1	Introducere	Scopul și domeniul de aplicare	3.1
2	Descriere generală	Utilizatori și caracteristici generale	3.2
3	Cerințe funcționale	Funcțiile sistemului	3.3
4	Cerințe nefuncționale	Performanță, securitate, fiabilitate	3.4
5	Interfețe	Ferestre, meniuri, interacțiuni	3.5
6	Restricții	Platforme și limitări tehnice	3.6
7	Anexe	Diagrame și materiale suplimentare	3.7
3.1. Introducere
Scop: acest document definește cerințele aplicației „ExpenseTracker”. Domeniu: aplicație multiplatformă pentru evidența veniturilor și cheltuielilor personale. Definiții: tranzacție – o înregistrare de venit sau cheltuială; categorie – grup de tranzacții de același tip; buget – limita de cheltuieli stabilită pentru o perioadă. Referințe: standardul IEEE 830 / ISO/IEC/IEEE 29148 pentru specificarea cerințelor.
3.2. Descriere generală
•	Perspectiva produsului: aplicație de sine stătătoare, cu opțiune de sincronizare în cloud.
•	Funcții principale: evidența tranzacțiilor, categorii, buget, rapoarte.
•	Caracteristici ale utilizatorilor: persoane fără pregătire specială; vârsta 14+.
•	Constrângeri: dezvoltare cu resurse limitate, utilizarea unor tehnologii gratuite/open-source.
•	Presupuneri: utilizatorul dispune de un dispozitiv cu ecran și (opțional) conexiune la internet.
Utilizatori și caracteristici generale:
Tip de utilizator	Caracteristici	Funcții folosite
Elev / student	Buget mic, folosește telefonul, nivel tehnic de bază	Tranzacții, categorii, dashboard
Angajat	Venituri regulate, vrea economii	Buget, rapoarte lunare, export
Familie	Buget comun, mai multe categorii	Categorii personalizate, rapoarte
Freelancer	Venituri neregulate	Venituri, rapoarte anuale, comparații
Toți utilizatorii au același rol („Utilizator”): fiecare vede și modifică doar datele proprii. Aplicația nu cere cunoștințe financiare speciale.
3.3. Cerințe funcționale
ID	Cerință	Prioritate
RF-01	Sistemul trebuie să permită utilizatorului să se înregistreze și să se autentifice.	Mare
RF-02	Sistemul trebuie să permită adăugarea unei cheltuieli cu: sumă, dată, categorie, descriere (opțional).	Mare
RF-03	Sistemul trebuie să permită adăugarea unui venit cu aceleași câmpuri.	Mare
RF-04	Sistemul trebuie să permită editarea unei tranzacții existente.	Mare
RF-05	Sistemul trebuie să permită ștergerea unei tranzacții, cu confirmare prealabilă.	Mare
RF-06	Sistemul trebuie să valideze datele introduse (suma > 0, data validă, categorie selectată).	Mare
RF-07	Sistemul trebuie să permită crearea, editarea și ștergerea categoriilor personalizate.	Medie
RF-08	Sistemul trebuie să afișeze pe dashboard soldul, totalul veniturilor, al cheltuielilor și ultimele tranzacții.	Mare
RF-09	Sistemul trebuie să permită căutarea și filtrarea tranzacțiilor după dată, categorie și sumă.	Medie
RF-10	Sistemul trebuie să permită stabilirea unui buget lunar și să avertizeze la atingerea a 80% și la depășirea lui.	Medie
RF-11	Sistemul trebuie să genereze un raport lunar cu totaluri pe categorii, grafic și comparație cu luna precedentă.	Mare
RF-12	Sistemul trebuie să permită exportul raportului în format PDF sau CSV.	Medie
RF-13	Sistemul trebuie să permită backup și restaurarea datelor.	Mică
3.4. Cerințe nefuncționale (performanță, securitate, fiabilitate)
ID	Categorie	Cerință
RN-01	Compatibilitate multiplatformă	Aplicația trebuie să funcționeze pe Android 8+, iOS 14+, Windows 10+, macOS și în browserele moderne (Chrome, Firefox, Edge, Safari).
RN-02	Adaptabilitate	Interfața trebuie să fie responsivă pentru ecrane de la 360 px (telefon) până la desktop.
RN-03	Performanță	Deschiderea aplicației ≤ 3 secunde; salvarea unei tranzacții ≤ 1 secundă; generarea raportului lunar ≤ 3 secunde pentru până la 5000 de înregistrări.
RN-04	Securitate	Parolele se stochează criptat (hash + salt); comunicarea se face prin HTTPS; fiecare utilizator are acces doar la datele proprii.
RN-05	Utilizabilitate	Adăugarea unei tranzacții trebuie să necesite maximum 3 pași; interfața disponibilă în română și engleză.
RN-06	Fiabilitate	Disponibilitate ≥ 99% a serviciului cloud; nicio pierdere de date la închiderea neașteptată a aplicației.
RN-07	Funcționare offline	Aplicația trebuie să permită introducerea datelor fără internet și să le sincronizeze ulterior.
RN-08	Mentenabilitate	Cod modular, documentat, versionat în Git.
RN-09	Accesibilitate	Contrast suficient al culorilor, dimensiune ajustabilă a textului.
3.5. Interfețe
Secțiunea descrie ferestrele, meniurile și interacțiunile utilizatorului cu aplicația.
Ferestre (ecrane):
Fereastră	Elemente principale	Scop
Autentificare / Înregistrare	Câmpuri email și parolă, buton „Intră”, link „Am uitat parola”	Accesul în aplicație
Dashboard	Sold, venituri vs. cheltuieli, progres buget, ultimele tranzacții, buton „+”	Imagine de ansamblu
Adaugă tranzacție	Tip, sumă, dată, categorie, descriere, buton „Salvează”	Introducerea datelor
Lista tranzacțiilor	Listă, căutare, filtre, buton „Șterge” cu confirmare	Vizualizare și ștergere
Categorii	Listă categorii, adăugare/editare/ștergere	Organizarea cheltuielilor
Buget	Limită lunară, limită pe categorii	Controlul cheltuielilor
Rapoarte	Alegere lună, grafic circular, grafic pe zile, buton „Export”	Analiză
Setări	Monedă, limbă, temă, notificări, backup	Personalizare
Meniul principal: Dashboard, Tranzacții, Categorii, Buget, Rapoarte, Setări, Ieșire. Meniul este accesibil din bara de navigare (mobil) sau din bara laterală (desktop).
Interacțiuni:
•	apăsarea butonului „+” deschide direct fereastra „Adaugă tranzacție” (maximum 3 pași);
•	la ștergere, sistemul afișează o fereastră de confirmare („Sigur doriți să ștergeți?”);
•	erorile de validare apar sub câmpul respectiv, în culoare roșie;
•	după salvare, sistemul afișează un mesaj de succes și actualizează dashboard-ul;
•	la depășirea bugetului, aplicația afișează o notificare.
Interfețe hardware, software și de comunicații:
ID	Tip	Cerință
RI-01	Hardware	Ecran tactil sau mouse și tastatură; minimum 100 MB spațiu liber.
RI-02	Software	Android 8+, iOS 14+, Windows 10+, macOS 12+ sau browser modern.
RI-03	Comunicații	Conexiune cu serverul prin HTTPS, API REST, format JSON.
RI-04	Notificări	Notificări locale/push pentru memento-uri și depășirea bugetului.
3.6. Restricții
Platforme:
Platformă	Versiune minimă	Tehnologie propusă
Android	8.0	Flutter / React Native
iOS	14	Flutter / React Native
Windows / macOS	Windows 10 / macOS 12	Aplicație web (PWA) sau desktop
Browsere	Chrome, Firefox, Edge, Safari (ultimele 2 versiuni)	HTML, CSS, JavaScript
Limitări tehnice și organizatorice:
•	se folosesc doar tehnologii gratuite sau open-source;
•	respectarea regulamentului GDPR privind datele personale;
•	ecran minim suportat: 360 px lățime;
•	fără conexiune la internet funcționează doar datele locale; sincronizarea se face la reconectare;
•	limitare de test: maximum 5000 de tranzacții pe lună per utilizator;
•	termen de dezvoltare a primei versiuni: 3 luni.
Presupuneri și dependențe: utilizatorul introduce datele manual; serviciul cloud pentru sincronizare; biblioteca de grafice; serviciul de notificări al platformei.
3.7. Anexe
Anexa A. Diagrame. Diagrama Use Case (adăugare/ștergere tranzacții) și diagrama Activity (generare raport lunar) se află în capitolul 4; prototipul Figma, în capitolul 5.
Anexa B. Model de date:
Entitate	Câmpuri principale
Utilizator	id, nume, email, parolă (hash), monedă, limbă
Tranzacție	id, tip (venit/cheltuială), sumă, dată, id_categorie, descriere, id_utilizator
Categorie	id, denumire, pictogramă, culoare, tip
Buget	id, lună, sumă_limită, id_categorie (opțional), id_utilizator
Suma are 2 zecimale și este strict pozitivă; la ștergerea unei categorii, tranzacțiile ei trec în „Altele”.
Anexa C. Cazuri de utilizare (rezumat):
Caz	Actor	Precondiție	Rezultat
Adăugare tranzacție	Utilizator	Este autentificat	Tranzacția este validată, salvată și afișată
Ștergere tranzacție	Utilizator	Există o tranzacție	După confirmare se șterge, soldul se recalculează
Generare raport lunar	Utilizator	Există tranzacții în luna aleasă	Se afișează totaluri, grafic, comparație
Anexa D. Criterii de acceptare:
•	o tranzacție validă se salvează în maximum 1 secundă;
•	o sumă ≤ 0 sau o dată invalidă este respinsă cu mesaj de eroare;
•	nicio tranzacție nu se șterge fără confirmare;
•	totalul raportului lunar coincide cu suma tranzacțiilor din lună;
•	aplicația rulează fără erori pe Android, iOS, Windows și în Chrome/Firefox/Edge;
•	parola nu este stocată în clar.
Anexa E. Matrice de trasabilitate (cerințe → module):
Cerință	Modul
RF-01	M1 Autentificare și profil
RF-02 – RF-06, RF-09	M3 Tranzacții
RF-07	M4 Categorii
RF-08	M2 Dashboard
RF-10	M5 Buget
RF-11, RF-12	M6 Rapoarte și statistici
RF-13, RN-07	M7 Sincronizare și backup
RN-01, RN-02, RN-09	Toate modulele (interfață)
RN-04	M1, M7 (securitate)
