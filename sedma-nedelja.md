* Završena je i 3d verzija programa. Postoji verzija koja omogucava da se vide samo sobe koje su nacrtane, omogućeno je i iscrtavanje krova, po želji (krov je crvene boje) klikom na taster R. Ponovnim klikom na R krov se gubi. Duplim (levim) klikom otvara se QColorDialog kojim se bira boja za zid. Model se rotira ali je dozvoljeno idodatno rotiranje putem miša. Model se pravi od sprata koji se nalazi na Drawarea. Druga verzija u 3d je promenjena perspektiva u odnosu na prethodnu verziju. Sada se korisnik nalazi unutar sobe u kome može da se kreće putem strelica. Nažalost, nije omogućeno fluidno kretanje iz jedne sobu u drugu već se to radi putem tastera. 
1. W- kreće se naviše 1 sprat
2. S- kreće se naniže 1 sprat
3. D- kreće se na odabranom spratu u sledeću sobu
4. A- kreće se na odabranom spratu u prethodnu sobu
Početna soba je prva soba koju je korisnik iscrtao na Drawingarea (to važi za svaki sprat).
Klikom na taster C otvara se dodatni prozor koji omogucava da se zameni bilo koja slika tj. tekstura. 
Obe verzije 3d su napravljene pomoću QOpenGl biblioteke tj. GLSL. U prvoj verziji se koriste boje a u drugoj teksture 
Promenjeno je rešenje sa prozorima i vratima (ne smeju da se crtaju van zida ali na drugačiji način). Takođe je omogućeno pravljenje dodatnih "dekorativnih" zidova (zidovi koji se prave putem 2 tačke). 
* Napomena: da bi se nacrtao prozor(vrata i "dekorativni" zidovi) se moraju nacrtati pod nekim uglom da bi se presek označio. Ponekad treba nekoliko puta pokušati da bi uspelo, bitno je pod nekim uglom preći preko linije zida.
