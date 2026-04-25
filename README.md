# 🎬 Movie Gold - Full Stack Application

Movie Gold je moderna Full Stack web aplikacija za pregled baze filmova, gledanje trailera i ostavljanje recenzija. Projekat je kreiran kao demonstracija povezivanja Java Spring Boot backend servisa sa React frontendom, koristeći MongoDB Atlas kao bazu podataka.

---

## 🚀 Tehnologije

### Backend
- **Java 17** - **Spring Boot 3** (Data MongoDB, Web)
- **MongoDB Atlas** (Cloud NoSQL baza)
- **Maven** (Dependency management)

### Frontend
- **React.js** (Hooks, Functional Components)
- **Axios** (HTTP klijent)
- **React Bootstrap** (UI komponente)
- **React Player** (YouTube integracija)

---

## ✨ Ključne funkcionalnosti

- ✅ **Carousel prikaz:** Dinamičan prikaz najnovijih filmova na početnoj strani.
- ✅ **Trailer modal:** Mogućnost gledanja trailera direktno iz aplikacije preko YouTube ID-a.
- ✅ **Sistem recenzija:** Korisnici mogu da ostave svoje mišljenje o filmu, koje se u realnom vremenu čuva i prikazuje.
- ✅ **CORS bezbednost:** Potpuno konfigurisan backend za bezbednu komunikaciju sa frontend klijentom.
- ✅ **Clean Code:** Jasno razdvojena logika aplikacije u `backend` i `frontend` foldere.

---

## 🛠️ Instalacija i pokretanje

### 1. Backend (Spring Boot)
1. Pozicionirajte se u `backend/` folder.
2. Kreirajte `.env` fajl (koristite `.env.example` kao šablon) i unesite vaše MongoDB kredencijale.
3. Pokrenite aplikaciju:
   ```bash
   mvn spring-boot:run
