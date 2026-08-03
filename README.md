# crsital-mysql2

Base de donnees MySQL 8, provisionnee via DxP (golden path `mysql`, ADR
S0-076 D2). Adaptee au dev/qualif -- pas de haute disponibilite, pas de
backup automatique.

## Connexion

Les credentials applicatifs (utilisateur non-root "app") sont dans le
Secret `dxp-db-crsital-mysql2` du namespace du service, jamais en dur
dans ce depot. `DATABASE_URL` contient la connection string complete.
`MYSQL_ROOT_PASSWORD` existe uniquement pour l'initialisation du
conteneur, pas destine a un usage applicatif.

## Stockage

PVC de 5Gi (valeur fixe pour l'instant, voir dxp-gp-template.yaml).
