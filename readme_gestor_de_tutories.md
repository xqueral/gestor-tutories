# 📅 Tutories Escolars — Gestor de Cites i Reserves

**Tutories Escolars** és una aplicació web sincronitzada en temps real per gestionar i reservar cites de tutoria sense solapaments. Permet a les famílies triar fàcilment una franja horària disponible des del mòbil o l'ordinador, mentre que el tutor disposa d'un panell privat protegit amb contrasenya per configurar dies i hores, establir el motiu de la reunió i gestionar les reserves.

👉 [**Accedeix a l'aplicació en viu aquí**](https://xqueral.github.io/tutories/)

## ✨ Característiques principals

### 👨‍👩‍👧‍👦 Vista Famílies (Accés obert)
* **Reserva ràpida i intuïtiva:** Visualització clara dels dies disponibles amb codi de colors (**verd** per a franges lliures i **vermell** per a franges ocupades).
* **Sense solapaments:** Un cop una família confirma la seva cita introduint el nom de l'alumne/a i del familiar, l'hora queda bloquejada a l'instant per a la resta d'usuaris.
* **Informació transparent:** Mostra automàticament el motiu o trimestre de la reunió establert pel tutor abans de confirmar la reserva.
* **Disseny responsiu:** Adaptat per reservar còmodament des de qualsevol telèfon mòbil, tauleta o ordinador.

### 🧑‍🏫 Mode Tutor (Accés protegit amb contrasenya)
* **Gestió flexible d'horaris:** Permet afegir hores soltes o generar blocs automàtics de franges cada 30 minuts per a qualsevol dia.
* **Tema de la reunió:** Selector ràpid amb opcions predefinides (*1r, 2n o 3r trimestre*), en blanc o amb un motiu personalitzat que s'assigna automàticament a les noves reserves.
* **Control total de l'agenda:** Consulta les dades de cada reserva (alumne/a, familiar i data de registre), allibera franges si hi ha un canvi de plans o elimina dies sencers.
* **Eina per compartir:** Botó integrat per copiar ràpidament l'enllaç de l'agenda i enviar-lo a les famílies.

### ⚡ Sincronització i Arquitectura
* **Temps real al núvol:** Connectat amb **Firebase Firestore** perquè qualsevol canvi fet pel tutor o reserva d'una família s'actualitzi a l'instant a tots els dispositius, amb mode local de suport automàtic.
* **Lleuger i autocontingut:** Desenvolupat en un únic fitxer `index.html` amb **Tailwind CSS** i icones **Lucide**, sense necessitat de servidor propi ni instal·lacions.

## 🚀 Com funciona

1. **Configuració inicial (Tutor):** Entra a l'aplicació, prem **Accés Tutor** a la barra superior, introdueix la contrasenya d'accés i afegeix els dies i franges horàries disponibles.
2. **Difusió:** Prem **Compartir amb Famílies** (o envia l'enllaç directe del web) per correu electrònic o plataforma escolar.
3. **Reserva (Famílies):** Les famílies obren l'enllaç, fan clic sobre una franja verda disponible, escriuen les dades de l'alumne/a i confirmen la cita.

## 📂 Estructura del projecte

```text
tutories/
├── index.html   # Aplicació completa (interfície famílies, panell tutor i connexió Firebase)
└── README.md    # Documentació i presentació del repositori
```