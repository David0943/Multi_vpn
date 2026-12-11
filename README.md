# Réseau d'entreprise multi-sites avec VPN IPsec – BLM.LAB

Projet Cisco Packet Tracer 9.0.1 : un siège et trois filiales reliés par des VPN IPsec à travers un Internet simulé. Les postes des filiales accèdent au serveur web du siège (`http://www.blm.lab`).

## Fichiers

| Fichier | Contenu |
| --- | --- |
| `BLM_MULTISITE.pkt` | Topologie Packet Tracer configurée (35 équipements) |
| `Rapport_reseau_multisites_VPN.pdf` | Rapport complet : configurations, tests, captures, problèmes rencontrés |

## Architecture

| Site | Réseau | Équipement de bordure | VPN vers le siège | État |
| --- | --- | --- | --- | --- |
| Siège – Tétouan | 10.10.0.0/16 | R-HQ (2911) | – (hub) | OK |
| Filiale 1 – Casablanca | 10.20.0.0/16 | R-F1 (2911) | GRE over IPsec + OSPF | OK |
| Filiale 2 – Rabat | 10.30.0.0/16 | R-F2 (2911) | IPsec site-à-site | OK |
| Filiale 3 – Tanger | 10.40.0.0/16 | ASA-F3 (ASA 5506-X) | IPsec IKEv1 | Configuré, tunnel non établi dans PT |

- **Internet simulé** : ISP-CORE (3560) + un routeur ISP par site, OSPF 100 ; serveur Internet 8.8.8.8.
- **Siège** : VLAN 10 ADMIN, 20 RH, 50 SERVEURS, 99 GESTION ; 2 switchs cœur 3560 (EtherChannel LACP, HSRPv2, OSPF MD5) ; 2 switchs d'accès 2960.
- **Serveurs (VLAN 50)** : SRV-WEB 10.10.50.10, SRV-DNS 10.10.50.11, SRV-DHCP 10.10.50.12, SRV-AAA-SYSLOG 10.10.50.13.

## Notions mises en œuvre

VLAN, trunks 802.1Q, VTP, Rapid-PVST, EtherChannel, HSRP, routage inter-VLAN (SVI et router-on-a-stick), OSPF multi-zones avec MD5, DHCP et relais, DNS, NAT/PAT avec exemption pour le VPN, ACL étendues, IPsec (ISAKMP + transform-set), GRE, ASA, SSH v2, port-security, BPDU Guard, DHCP snooping, Syslog, NTP.

## Identifiants

| Usage | Valeur |
| --- | --- |
| `enable` routeurs et switchs | `cisco123` |
| SSH / console ISP-HQ | `admin` / `Admin@123` |
| `enable` ASA | `Cisco@123` |
| Clé VPN pré-partagée | `BLMvpn2026` |
| Clé OSPF MD5 | `BLMospf` |
| Mot de passe VTP | `BLMvtp` |

## Utilisation

1. Ouvrir `BLM_MULTISITE.pkt` et attendre environ une minute la convergence (STP, OSPF, HSRP). Le bouton d'avance rapide du temps accélère l'attente.
2. Sur les PC : `ipconfig /renew` dans l'invite de commandes.
3. Sur ASA-F3 uniquement (Packet Tracer ne sauvegarde pas ces lignes) :
   ```
   enable
   configure terminal
   crypto ipsec ikev1 transform-set TS-BLM esp-aes-256 esp-sha-hmac
   crypto map VPN-MAP 10 set ikev1 transform-set TS-BLM
   ```
4. Tester depuis PC-F1-A ou PC-F2-A : navigateur → `http://www.blm.lab`. Le premier ping à travers un VPN perd 1 à 2 paquets (négociation IKE).

## Vérifications utiles

```
show crypto isakmp sa        ! QM_IDLE = phase 1 établie
show crypto ipsec sa         ! compteurs encaps/decaps
show ip ospf neighbor
show standby brief
show etherchannel summary
show ip nat translations
```

## Limites connues (Packet Tracer)

- GRE over IPsec ne fonctionne que pour une seule filiale : les paquets vers la destination du tunnel repartent dans le tunnel. La filiale 2 utilise donc de l'IPsec simple.
- PT ne gère ni `clear crypto sa` ni le DPD : après une modification VPN, enregistrer puis rouvrir le fichier.
- ASA : pas de double NAT (la filiale 3 n'a pas d'accès Internet), transform-set perdu au redémarrage, tunnel bloqué en `MM_NO_STATE`.

Le détail des configurations et des corrections figure dans le rapport PDF.
