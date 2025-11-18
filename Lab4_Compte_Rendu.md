# 📘 Lab 4 – Configuration et Administration d’un Réseau Windows Server 2025

*Auteur : Achref*

---

## 📌 Introduction

Ce rapport présente la réalisation complète du **Lab 4 : Windows Server 2025**, incluant Hyper-V, Active Directory (AD DS), DHCP, DNS, NAT, Hyper-V imbriqué, et tests réseau.

---

# 🧩 PARTIE 1 — Mise en place de l’infrastructure

## 🔹 Étape 1 — Création des machines virtuelles (Hyper-V)

![Création VM Windows Server](images/2.png)  
![Création VM Windows 10](images/6.png)

---

## 🔹 Étape 2 — Changement des noms des machines

- Serveur → **SRV-Achref**  
- Client → **WIN10-Achref**


---

## 🔹 Étape 3 — Configuration des adresses IP

| Machine | Adresse IP | Rôle |
|--------|------------|------|
| Windows Server 2025 | 10.1.1.100/24 | NIC interne |
| Windows 10/11 | 10.1.1.120/24 | NIC interne |

![IP Serveur](images/4.png)  
![IP Client](images/7.png)

---

## 🔹 Étape 4 — Installation d’Active Directory (AD DS)

![Installation AD DS](images/12.png)  
![Promotion en DC](images/13.png)

---

## 🔹 Étape 5 — Intégration de Windows 10/11 dans le domaine

![Join Domain](images/join_domain.png)  
![Connexion Domaine](images/login_domain.png)

---

## 🔹 Étape 6 — Création de l’utilisateur “tekno”

![Création Tekno](images/user_tekno.png)  
![Ajout Domain Admin](images/tekno_domain_admin.png)

---

## 🔹 Étape 7 — Installation et configuration DHCP

- Étendue : 10.1.1.150 – 10.1.1.200  
- Passerelle : 10.1.1.100  
- DNS : 10.1.1.100, 8.8.8.8

![Configuration DHCP](images/dhcp_scope.png)  
![Test IP Client](images/dhcp_client_ip.png)

---

# 🧩 PARTIE 2 — Routage et Accès Internet

## 🔹 Étape 8 — Installation du rôle Accès distant

![Installation NAT](images/nat_setup.png)  

## 🔹 Étape 9 — Test accès Internet

![Ping 8.8.8.8](images/ping_8.8.8.8.png)  
![Test navigation](images/internet_browser.png)

## 🔹 Étape 10 — Installation Windows Admin Center (WAC)

![WAC Interface](images/wac_interface.png)  
![Ajout Utilisateur Toto](images/wac_add_toto.png)

---

# 🧩 PARTIE 3 — Hyper-V, DNS et Tests

## 🔹 Étape 11 — Activation Hyper-V & VM TinyCore

```powershell
Set-VMProcessor -VMName "SRV-Achref" -ExposeVirtualizationExtensions $true
