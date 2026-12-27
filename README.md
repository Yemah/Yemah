# Steeve WOMO

**Administrateur systèmes et réseaux** · Sécurité des infrastructures · Azure

[Me contacter sur LinkedIn](https://www.linkedin.com/in/steeve-womo/) · [Voir mon portfolio Azure](https://github.com/Yemah/PEEA-Platform-Portfolio)

## À propos de moi

Chez **BSRQ.MEDIA**, j’ai administré l’infrastructure de deux sites. L’une de mes missions a été de centraliser les accès à distance tout en limitant les ressources accessibles à chaque utilisateur.

- **Identités et accès** — J’ai déployé un bastion Apache Guacamole et intégré l’authentification unique (SSO) avec Microsoft Entra ID via SAML. J’ai configuré les droits dans Guacamole pour que chaque utilisateur retrouve les connexions autorisées selon son rôle.
- **Systèmes et virtualisation** — J’ai administré des serveurs Windows et Linux ainsi que des machines virtuelles sous Proxmox. Sous Windows Server, j’ai géré Active Directory, les stratégies de groupe (GPO) et les services DNS et DHCP.
- **Réseau et disponibilité** — J’ai segmenté le réseau en cinq VLAN, configuré les VPN intersites et mis en place une liaison Internet de secours.
- **Supervision et documentation** — J’ai supervisé une trentaine d’équipements avec Zabbix et documenté une quarantaine d’équipements ainsi que le plan d’adressage dans NetBox.

Dans mon laboratoire Azure, je poursuis ce travail sur les droits d’accès et la continuité de service. Avec PEEA, j’ai notamment testé le retour à une version précédente et la restauration d’une base PostgreSQL.

Je recherche un **CDI en administration systèmes et réseaux en France**, avec des missions de sécurisation et d’automatisation des infrastructures.

**Certifications** · Cisco CCNA (200-301) · Microsoft Azure Fundamentals (AZ-900)

## PEEA Platform · Un billet, une seule entrée

Que se passe-t-il si deux agents scannent le même billet à deux portes différentes ? Dans ce laboratoire, **Gate** valide le passage et **Dashboard** permet au superviseur de consulter les entrées et les refus en lecture seule.

J’ai déployé les deux applications dans un environnement privé Azure Container Apps avec Terraform. Pour publier les images, j’ai configuré GitHub Actions avec une identité fédérée via OIDC.

| Exercice | Résultat observé |
| --- | --- |
| Simuler des refus d’accès | J’ai reçu les deux courriels d’Azure Monitor au déclenchement puis à la résolution de l’alerte. |
| Revenir à la version précédente | Les tests HTTPS privés ont réussi après le déploiement, le retour arrière et le redéploiement. |
| Restaurer PostgreSQL à un instant choisi | La copie contenait le témoin créé avant cet instant. Celui créé après était absent. Les trois tables métier correspondaient à la source. |

La restauration a permis de vérifier l’intégrité des données. La validation SQL a eu lieu le lendemain, donc le délai de reprise visé d’une heure reste à démontrer.

[Schéma et étude de cas](https://github.com/Yemah/PEEA-Platform-Portfolio#architecture-et-acc%C3%A8s) · [Fiche PDF](https://github.com/Yemah/PEEA-Platform-Portfolio/blob/main/PEEA-Platform-Azure.pdf) · [Résultats et limites](https://github.com/Yemah/PEEA-Platform-Portfolio/blob/main/RESULTATS.md)

## Autres projets

- **[Clinique Le Châtelet](https://github.com/Yemah/clinique-chatelet-secure-infra)** · Dans une clinique fictive, j’ai étudié la segmentation du réseau, la haute disponibilité des pare-feu et la détection d’incidents avec Wazuh.
- **[NTIC Center](https://github.com/Yemah/ntic-center-infra)** · J’ai utilisé Terraform et Ansible pour décrire une infrastructure hybride associant VMware vSphere, AWS et Azure, avec une supervision par Zabbix.
