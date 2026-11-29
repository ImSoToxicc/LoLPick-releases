<p align="center">
  <img src="docs/logo.svg" width="96" alt="LoLPick">
</p>

<h1 align="center">LoLPick</h1>

<p align="center">
  <b>Ton téléphone devient la télécommande de League of Legends.</b><br>
  Lance la recherche, accepte la partie, bannis et choisis ton champion… sans être devant le PC.
</p>

<p align="center">
  <a href="https://github.com/ImSoToxicc/LoLPick-releases/releases/latest/download/LoLPick.exe"><img src="https://img.shields.io/badge/T%C3%A9l%C3%A9charger-LoLPick.exe-c8aa6e?style=for-the-badge&logo=windows&logoColor=white" alt="Télécharger LoLPick.exe" height="44"></a>
</p>

<p align="center">
  <a href="https://github.com/ImSoToxicc/LoLPick-releases/releases/latest"><img src="https://img.shields.io/badge/version-v1.4.2-0ac8b9" alt="Version"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0b1220" alt="Windows 10 et 11">
  <img src="https://img.shields.io/badge/installation-aucune-0b1220" alt="Aucune installation">
  <img src="https://img.shields.io/badge/prix-gratuit-0b1220" alt="Gratuit">
</p>

<br>

<table align="center">
  <tr>
    <td align="center"><img src="docs/salon.jpg" width="230" alt="Choix du mode et des rôles"><br><sub><b>Mode de jeu et rôles</b></sub></td>
    <td align="center"><img src="docs/partie-trouvee.jpg" width="230" alt="Partie trouvée"><br><sub><b>Partie trouvée</b></sub></td>
    <td align="center"><img src="docs/ban.jpg" width="230" alt="Bannir un champion"><br><sub><b>Ban</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/choix.jpg" width="230" alt="Choisir son champion"><br><sub><b>Choix du champion</b></sub></td>
    <td align="center"><img src="docs/composition.jpg" width="230" alt="Composition finale"><br><sub><b>Composition finale</b></sub></td>
    <td align="center"><img src="docs/accueil.jpg" width="230" alt="Lancer League à distance"><br><sub><b>Lancer League à distance</b></sub></td>
  </tr>
</table>

---

## ✨ Ce que tu peux faire depuis ton téléphone

| | Fonction |
| :---: | --- |
| 🚀 | **Lancer League** à distance, même si le Riot Client est fermé, sans cliquer sur « Jouer » |
| 🎮 | **Choisir le mode de jeu** et tes **deux rôles** |
| 🔎 | **Lancer ou annuler la recherche**, avec le chrono et le temps estimé |
| ✅ | **Accepter la partie trouvée** : un bip (et une vibration sur Android) te prévient, et l'écran du téléphone reste allumé pendant la recherche pour ne pas la rater |
| 🚫 | **Bannir** un champion : tous ceux qui ne sont pas déjà bannis |
| 🔒 | **Choisir ton champion** : recherche par nom et **filtre par poste** (haut, jungle, milieu, bas, support), comme dans le client. Seuls les champions vraiment jouables sont proposés (ni bannis, ni pris, et possédés en classée) |
| 👀 | **Suivre toute la sélection** en direct : bans, choix des deux équipes, intentions de tes alliés, minuteur |
| ✨ | Changer tes **sorts d'invocateur**, utiliser le **banc et la relance** en ARAM |
| 🔁 | **Rejouer** en un clic à la fin de la partie |

Prépare ton ban ou ton champion à l'avance : LoLPick le survole tout seul dès que ton tour arrive, il ne reste qu'à valider.

## 🚀 Démarrer en 3 étapes

1. **[Télécharge `LoLPick.exe`](https://github.com/ImSoToxicc/LoLPick-releases/releases/latest/download/LoLPick.exe)** et double-clique dessus. Rien à installer, pas de compte à créer.
2. Une petite fenêtre s'ouvre sur le PC. **Scanne son QR code** avec l'appareil photo de ton téléphone, connecté au **même Wi-Fi** que le PC.
3. **C'est prêt !** Lance League depuis le téléphone (ou normalement sur le PC) : LoLPick s'y connecte tout seul.

> [!TIP]
> Le téléphone te propose ensuite l'adresse **`lolpick.local:8787`**. Ajoute-la à ton écran d'accueil : elle reste valable même quand ta box change l'adresse du PC.

<p align="center">
  <img src="docs/fenetre-pc.png" width="420" alt="Fenêtre LoLPick sur le PC">
  <br><sub>La fenêtre sur le PC : état de League, QR code et téléphones connectés</sub>
</p>

## 💡 Bon à savoir

- **Fermer la fenêtre ne coupe pas LoLPick.** Il reste dans la zone de notification, à côté de l'horloge (sous Windows 11, parfois derrière la flèche `^`). Clic sur l'icône pour rouvrir la fenêtre, clic droit → *Quitter LoLPick* pour l'arrêter.
- **Pour lancer le jeu à distance**, coche « Rester connecté » dans le Riot Client.
- **Tout reste chez toi** : LoLPick fonctionne uniquement sur ton réseau local. Rien ne passe par Internet, aucune donnée n'est envoyée nulle part.

## 🛠️ Si ça bloque

<details>
<summary><b>Windows affiche « Windows a protégé votre ordinateur »</b></summary>

<br>

LoLPick n'est pas signé numériquement (un certificat coûte cher), donc Windows ne le connaît pas. Clique sur **Informations complémentaires**, puis **Exécuter quand même**. Ce message n'apparaît qu'une fois.

Sous Windows 11, si le **contrôle intelligent des applications** est activé, il bloque les programmes non signés : il faut le désactiver dans *Sécurité Windows → Contrôle des applications et du navigateur*.

</details>

<details>
<summary><b>Le téléphone n'arrive pas à se connecter</b></summary>

<br>

- Vérifie que le téléphone est sur **le même Wi-Fi** que le PC : pas en 4G/5G, pas sur un Wi-Fi invité.
- Si la fenêtre LoLPick affiche un encadré **Pare-feu Windows**, clique sur **Autoriser LoLPick** et accepte la demande de Windows.
- Si `lolpick.local` ne répond pas, utilise l'adresse en chiffres affichée dans la fenêtre (ou rescanne le QR code).
- Un antivirus avec son propre pare-feu (Norton, Kaspersky, Bitdefender…) peut bloquer LoLPick : autorise-le dans ses réglages.

</details>

<details>
<summary><b>Mon antivirus a mis LoLPick en quarantaine</b></summary>

<br>

Certains antivirus se méfient par principe d'un programme inconnu qui communique sur le réseau local. Restaure le fichier depuis la quarantaine et ajoute-le aux exceptions.

</details>

<details>
<summary><b>Mettre à jour LoLPick</b></summary>

<br>

Clic droit sur l'icône LoLPick → *Quitter LoLPick*, remplace l'ancien `LoLPick.exe` par la [dernière version](https://github.com/ImSoToxicc/LoLPick-releases/releases/latest), puis relance-le. Tes réglages sont conservés.

</details>

<details>
<summary><b>Pourquoi le fichier fait ~90 Mo ?</b></summary>

<br>

Tout ce dont LoLPick a besoin est embarqué dans ce seul fichier : il n'y a rien d'autre à installer. Tu peux même le copier sur une clé USB et l'utiliser sur un autre PC.

</details>

## 📋 Configuration requise

| | Ce qu'il faut |
| --- | --- |
| 💻 **PC** | Windows 10 ou 11 (64 bits) avec le client League of Legends officiel de Riot |
| 📱 **Téléphone** | Android ou iPhone, n'importe quel navigateur récent |
| 📶 **Réseau** | Le PC et le téléphone sur le même Wi-Fi / la même box |

## 🔒 Sécurité

LoLPick ne touche ni au jeu ni à ses fichiers : il dialogue avec le client League via l'interface que le client met lui-même à disposition sur le PC, et ne pilote que le salon, la recherche et la sélection des champions.

N'importe quel appareil connecté au même réseau peut ouvrir la page LoLPick. C'est pratique à la maison, mais évite de le laisser tourner sur un réseau partagé (Wi-Fi public, LAN party, colocation).

---

<p align="center"><sub>LoLPick n'est ni approuvé ni soutenu par Riot Games et ne reflète pas les opinions de Riot Games ni de quiconque officiellement impliqué dans la production ou la gestion de League of Legends. League of Legends et Riot Games sont des marques déposées de Riot Games, Inc.</sub></p>
