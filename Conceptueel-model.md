# Conceptueel Model - 👗 ClosetConnect


Onderstaand diagram toont de datastructuur van **ClosetConnect**. Het model visualiseert hoe gebruikers, artikelen, reservaties en reviews met elkaar in verbinding staan.


<a href="https://github.com/user-attachments/assets/d54d0736-f97c-4327-9e2b-810ad0ae92fb" target="_blank">
  <img src="https://github.com/user-attachments/assets/d54d0736-f97c-4327-9e2b-810ad0ae92fb" width="600" alt="Conceptueel Model" />
</a>

---

## Toelichting van de entiteiten

* **Gebruiker:** Bevat de basisgegevens van zowel huurders als verhuurders. Eén gebruiker kan meerdere artikelen aanbieden en meerdere reservaties maken.
* **Artikel:** De kledingstukken die worden aangeboden. Elk artikel is gekoppeld aan één verhuurder (Gebruiker).
* **Reservatie:** De transactie tussen een huurder en een artikel voor een specifieke periode. Hier wordt ook het totaalbedrag berekend.
* **Review:** Na een reservatie kan er een review worden achtergelaten. Deze bevat een cijfer (0-5) en tekstuele feedback over de ervaring.