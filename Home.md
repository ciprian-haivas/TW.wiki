Raport TW

	Saptamana 1: Brainstorming -> am decis o arhitectura pe baza cerintelor, am decis cum se vor semna petitiile, ce se va afisa pe pagina personala a user-ului cum va fi afisata unei persoane neinregistrate petitia si modul in care va semna;
	Saptamana 2: Am facut bazele de date si modalitati de interogare pentru a afisa exact ceea ce ne trebuie intrun mod eficient (ex: indecsi, functii, proceduri);
	Saptamana 3: Am actualizat designul pentru tot ce am realizat in saptamana 2 si am inceput lucrul la HTML. Un logo pentru pagina si detaliile minore pentru aspectele paginilor.
	Saptamana 4: Am testat si reparat anumite probleme care nu functionau din saptamanile precedente.

Pet4Web
Proiectul este un site pentru petitii online unde oricine se poate inregistra si crea petitii, oricine poate semna petitii dand doar informatii: nume, prenume, email (acesta va fi unic) si exista un admin cu acces la toate bazele de date. Proiectul contine 4 pagini: main page, register page, user page – cu toate petitiile userului,  sign page – fiecare petitie va avea o pagina unde oricine poate semna.
Main page: este pagina de baza de unde te poti loga sau inregistra. Logarea se va face pe baza unui username si a unei parole, in timpul logarii se face o interogare asupra tabelei Users unde se va verifica validitatea datelor de logare. In cazul in care logarea a avut succes , userul va fi redirectionat spre pagina lui.
Register page: este pagina unde oricine se poate inregistra alegand un username, o parola si nume, accesta va primi un id automat la insertul in tabela.
User page: este pagina unde dupa logare un user poate sa isi vada toate petitiile cu posibilitatea de administrare a acestora.
Sign page: este pagina unde oricine poate intra si semna o petitie, aceasta este diferita si specifica pentru fiecare petitie. Pentru semnarea unei petitii persoana trebuie sa ofere email-ul, numele, prenumele si locatia, acestea fiind salvate separat in tabela Signers. In cazul in care la introducerea email-ului accesta este gasit in baza de date, numele, prenumele si locatia vor fi completate automat in tabela specifica proprietarului petitiei.

