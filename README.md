# README

---

### Contexte

Liste des VMs avec leurs noms et mot de passe respectifs :

|  | @IP | Nom | MdP |
| --- | --- | --- | --- |
| Roxane Bouvelot 1 | 192.168.170.166  | tls-ca-bouvelor | bouvelor2 |
| Roxane Bouvelot 2 | 192.168.170.128 | tls-serv-bouvelor | bouvelor2 |
| Zach Frechin 1 | 192.168.170.156  | tls-serv-frechinz | frechinz |
| Zach Frechin 2 | 192.168.170.122 | tls-ca-frechinz | frechinz |

CA Racine : 192.168.170.178

Les pass-phrases seront donc toujours `bouvelor` ou `frechinz`.

---

### Question 1

> *Soit un message M dont on souhaite assurer la confidentialité, rappeler le calcul réalisé pour chiffrer ce message en utilisant RSA. On notera C le message chiffré. Votre calcul doit faire intervenir les paramètres trouvés à la question 1. Rappeler comment l’opération inverse (déchiffrement) est réalisée.*
> 
- **Réponse**
    
    On considère la clé publique (n,e)(n,e) et la clé privée (n,d)(n,d), obtenues à partir de deux grands nombres premiers p,qp,q :
    
    - n=p×qn=p×q
    - φ(n)=(p−1)(q−1)φ(n)=(p−1)(q−1)
    - on choisit ee tel que gcd⁡(e,φ(n))=1gcd(e,φ(n))=1
    - on calcule d≡e−1(modφ(n))d≡e−1(modφ(n))
    
    Pour chiffrer un message MM (représenté comme un entier 0≤M<n0≤M<n, après padding conforme, ex. OAEP) :
    
    C≡M e    (mod n)
    
    C≡Me(mod n)
    
    Le déchiffrement s’effectue avec la clé privée :
    
    M≡C d    (mod n)
    
    M≡Cd(mod n)
    
    Le padding (p. ex. RSAES-OAEP) est indispensable en pratique pour la sécurité ; les formules ci-dessus décrivent le cœur mathématique.
    

### Question 2

> *Rappeler le rôle de la méthode Diffie-Hellman.*
> 
- **Réponse**
    
    Diffie–Hellman (DH, ou ECDH sur courbes elliptiques) sert à **négocier un secret partagé** entre deux parties sur un canal non sûr **sans le transmettre**. Chacun choisit un secret éphémère, échange une valeur publique, et calcule le même secret :
    
    - paramètres publics : grand premier pp et générateur gg (ou un groupe elliptique)
    - Alice : choisit aa, envoie A=ga  pA=gamodp
    - Bob : choisit bb, envoie B=gb  pB=gbmodp
    - secret partagé : K=Ba≡Ab≡gab(modp)K=Ba≡Ab≡gab(modp)
    
    En TLS moderne (ECDHE), l’usage **éphémère** apporte la **forward secrecy** (compromettre plus tard la clé du serveur ne révèle pas les sessions passées). DH seul **n’authentifie pas** ; l’authentification vient des certificats/signatures TLS.
    

### Question 3

> *Donner 4 informations importantes contenues dans un certificat.*
> 
- **Réponse**
    
    Un certificat contient notamment (au moins quatre demandées) :
    
    1. **Sujet (Subject DN)** : identité du titulaire (CN, O, OU, L, ST, C).
    2. **Clé publique du sujet** (+ algorithme et taille) : “Subject Public Key Info”.
    3. **Émetteur (Issuer DN)** : autorité qui a signé le certificat.
    4. **Période de validité** : Not Before / Not After (dates de début/fin).
    
    Souvent utiles aussi :
    
    — **Numéro de série** ; **Algorithme de signature** + **signature** ;
    
    — **Extensions** : Basic Constraints (CA ou non), Key Usage / Extended Key Usage, **Subject Alternative Name (SAN)**(noms DNS), CRL Distribution Points, Authority Information Access (OCSP/CA Issuers).
    

### Question 4

> *Lorsque Bob se connecte en https au site [www.alice.com](http://www.alice.com/), indiquer, en les détaillant un minimum, toutes les étapes pour l’authentification du site de Alice. On considère que le certificat d’Alice a été délivré par ca1 et que le certificat de ca1 a été délivré par root-ca.*
> 
- **Réponse**
    
    Cas moderne **TLS 1.3** (idée similaire en 1.2) :
    
    1. **ClientHello (Bob)**
        
        Bob propose versions/cipher suites et envoie un key share (ECDHE).
        
    2. **ServerHello (Alice)**
        
        Alice choisit la suite chiffrée et les paramètres ECDHE. Les clés de session sont dérivées.
        
    3. **Envoi du/ des certificats (Certificate)**
        
        Le serveur envoie **son certificat** pour `www.alice.com` **et la chaîne** jusqu’à l’autorité intermédiaire **ca1** (souvent le **root-ca** n’est pas envoyé).
        
        Chaîne typique :
        
        - Certificat serveur **Alice** (Subject = *.alice.com / SAN = [www.alice.com](http://www.alice.com/)) **signé par ca1**
        - Certificat **ca1** **signé par root-ca**
    4. **CertificateVerify (preuve de possession)**
        
        Alice **signe** un transcript du handshake avec **sa clé privée** afin de prouver qu’elle possède la clé liée au certificat présenté.
        
    5. **Finished (serveur puis client)**
        
        Messages d’achèvement authentifiés (intégrité du handshake).
        
    6. **Vérifications côté Bob (authentification d’Alice)**
        - **Vérif. de la chaîne** : la signature du cert. d’Alice est vérifiée avec la clé publique de **ca1** ; la signature du cert. de **ca1** est vérifiée avec la clé publique de **root-ca** que Bob possède déjà dans son **magasin de confiance**.
        - **Vérif. du nom d’hôte** : `www.alice.com` doit apparaître dans le **SAN** du certificat.
        - **Période de validité** : dates OK.
        - **Usages** : Key Usage / Extended Key Usage compatibles (ex. TLS Web Server Auth).
        - **Révocation** (si activée) : OCSP stapling/CRL.
        - **CertificateVerify** : signature valide avec la **clé publique du certificat serveur**.
    
    Si toutes ces vérifications passent, **le site d’Alice est authentifié** et Bob peut chiffrer ses requêtes HTTP avec les clés de session dérivées (confidentialité + intégrité).
    

### Question 5

> *Quelle est la longueur du « n » généré ? Rappeler les calculs mis en œuvre pour chiffrer un message M puis pour déchiffrer ? Le « publicExponant » est-il difficile à deviner pour un pirate ? Est-ce problématique ?*
> 
- **Réponse**
    
    — **Commandes**
    
    ```bash
    # générer une bi-clé RSA de **1024** bits, et pour stocker celle-ci dans un fichier
    openssl genpkey -algorithm RSA -out rsa_keys.pem -pkeyopt rsa_keygen_bits:1024
    
    # afficher et vérifier cette clé
    openssl rsa -in rsa_keys.pem -text -noout
    ```
    
    **— Longueur de n**
    
    En générant une clé de **1024 bits**, alors le **modulus n** fait **1024 bits** (≈ **128 octets**, soit ≈ **256 chiffres hexadécimaux**).
    
    **— Calculs de chiffrement/déchiffrement**
    
    - Alice veut **envoyer** un message M chiffré à Bob : $C = E_{K_{PUB_{Bob}}}(M)$
    - Bob **reçoit** C et déchiffre le message : $M = D_{K_{PRIV_{Bob}}}(C)$
    
    — **PublicExponant**
    
    Le `publicExponant` (e) est public par définition et souvent vaut **65537 (0x10001).**
    
    Il est donc trivial à connaître et **ce n’est pas problématique** car la sécurité repose sur la confidentialité de d, pas sur le secret de e.
    

 

### Question 6

> *Y-a-t-il un intérêt à chiffrer une clé publique ? À chiffrer une clé privée ?*
> 
- **Réponse**
    
    — **Commandes**
    
    ```bash
    # chiffrer la clé privée 
    openssl rsa -in rsa_keys.pem -aes128 -out rsa_keys_cyphered.pem
    
    # extraire la partie publique depuis la clé privée **chiffrée**
    openssl rsa -in rsa_keys_cyphered.pem -pubout -out pub.pem
    
    # afficher la clé publique
    cat pub.pem
    ```
    
    — **Intérêt de chiffrer une clé publique**
    
    Il n’y a aucun intérêt. Par définition elle est destinée à être **diffusée**. La chiffrer n’apporte rien (au pire, on signe si on veut garantir l’**intégrité**/l’authenticité de sa provenance).
    
    — **Intérêt de chiffrer une clé privée**
    
    C’est **indispensable** car on protège le fichier avec une **passphrase** et un chiffrement (ex. `-aes128`/`-aes256`).
    
    — **Fichier en clair inutile**
    
    Après avoir produit la version chiffrée, le fichier en clair `rsa_keys.pem` **ne doit pas rester** (supprimer de façon sûre).
    

### Question 7

> *Rechercher sur Internet quel est l’encodage utilisé pour la clé ? Quel est l’avantage de cet encodage ?*
> 
- **Réponse**
    
    — **Commandes**
    
    ```bash
    # interpréter et afficher la clé publique
    openssl rsa -pubin -in pub.pem -text -noout
    ```
    
    — **Encodage**
    
    `pub.pem` est en **PEM** : c’est un **ASN.1 DER binaire** **encodé en Base64** et armuré **ASCII** entre des bornes.
    
    — **Avantages**
    
    - **Transport texte** sûr (copier-coller, e-mail, Git) sans corruption binaire
    - **Délimiteurs** BEGIN / END explicites → détection facile
    - Compatible multi-OS / outils ; DER binaire est parfait pour machines, **PEM** est pratique pour les humains / l’outillage

### Question 8

> *Retrouve-t-on bien les éléments attendus ? Pourquoi est-il intéressant de disposer d'un fichier à part contenant uniquement la clé publique ?*
> 
- **Réponse**
    
    — **Commandes**
    
    ```bash
    # renommer le fichier
    mv pub.pem pub.bouvelor.pem
    ```
    
    — **Éléments attendus**
    
    - **Public-Key: (1024 bit)** → longueur de n
    - **Modulus** → n en hexadécimal
    - **Exponent: 65537 (0x10001)** → e
    
    — **Raison fichier séparé**
    
    - **Diffusion facile et sûre** (à partager, publier sur serveur web, Git…)
    - **Principe du moindre privilège** : éviter toute exposition de la clé privée
    - **Permissions simplifiées** (pas de passphrase, pas de secret à protéger)
    - **Interop** : beaucoup d’outils/services ne demandent que la **clé publique**

### Question 9

> *Quelle clé doit-on utiliser pour chiffrer un message RSA lorsqu'on veut l’envoyer de manière confidentielle ?*
> 
- **Réponse**
    
    — **Commandes**
    
    ```bash
    # installer et démarrer Apache (httpd)
    sudo dnf install -y httpd
    sudo systemctl start httpd
    sudo systemctl enable httpd   # (optionnel, au redémarrage)
    
    # ouvrir le port 80 (firewalld)
    sudo firewall-cmd --add-port 80/tcp --permanent
    sudo firewall-cmd --reload
    
    # publier la clé publique
    sudo cp pub.bouvelor.pem /var/www/html/pub.bouvelor.pem
    
    # donner ma clé publique au voisin
    hostname -I
    
    # récupérer la clé plublique du voisin
    curl -o frechinz.pub.pem http://192.168.170.122/pub.frechinz.pem
    
    # vérifier la clé récupérée
    openssl rsa -pubin -in voisin.pub.pem -text -noout
    ```
    
    — **Chiffrement confidentiel**
    
    Pour envoyer un message RSA **à son voisin**, on chiffre avec **sa clé publique** :
    
    $C=E_{K_{PUB_{Voisin}}​​}(M)⇒M=D_{K_{PRIV_{Voisin}}​​}(C)$
    

### Question 10

> *Rechercher tous les paramètres de la commande openssl pkeyutl -encrypt … pour chiffrer un message. Le message en clair sera dans un fichier nommé clair.txt. Ce fichier contiendra
« Bonjour de votre_nom ». Le message chiffré devra s’appeler cipher.bin.*
> 
- **Réponse**
    
    — **Commandes**
    
    ```bash
    # Enregistrer un message dans un fichier
    echo -n "Bonjour de Rox" > clair.txt
    
    # Encrypter le message
    openssl pkeyutl -encrypt   -inkey pub.frechinz.pem -pubin   -in clair.txt   -out cipher.bin   -pkeyopt rsa_padding_mode:pkcs1
    
    # Visualiser le chiffré
    hexdump -C cipher.bin
    ```
    
    — **Paramètres utiles**
    
    - `encrypt` : mode chiffrement
    - `inkey <fichier>` : clé utilisée (ici **publique** du voisin)
    - `pubin` : précise que `inkey` est une **clé publique**
    - `in <fichier>` / `out <fichier>` : clair → chiffré
    - `pkeyopt name:value` : options RSA
        - `rsa_padding_mode:{oaep|pkcs1}`
        - `rsa_oaep_md:{sha1|sha256|…}` *(hash OAEP)*
        - `rsa_mgf1_md:{sha1|sha256|…}` *(hash MGF1)*

### Question 11

> *Chiffrer plusieurs fois le même fichier clair.txt, et enregistrer le résultat dans les fichiers cipher.bin.1, cipher.bin.2. Comparer les contenus des différents messages chiffrés. Sont-ils identiques ? Est-ce normal ? Justifier.*
> 
- **Réponse**
    
    — **Commandes**
    
    ```bash
    # Encrypter dans cipher.bin.1
    openssl pkeyutl -encrypt   -inkey pub.frechinz.pem -pubin   -in clair.txt   -out cipher.bin.1   -pkeyopt rsa_padding_mode:pkcs1
    
    # Encrypter dans cipher.bin.2
    openssl pkeyutl -encrypt   -inkey pub.frechinz.pem -pubin   -in clair.txt   -out cipher.bin.2   -pkeyopt rsa_padding_mode:pkcs1
    
    # Afficher cipher.bin.1 et cipher.bin.2
    hexdump -C cipher.bin.1 | head
    hexdump -C cipher.bin.2 | head
    
    # Comparer les 2 messages chiffrés
    cmp -l cipher.bin.1 cipher.bin.2 || true
    
    # ---------------------------------------------------------------------------
    # Publier mon ciffré
    sudo cp cipher.bin.1 /var/www/html/cipher.bouvelor.bin
    
    # Récupérer le chiffré de mon voisin
    curl -o cipher.frechinz.bin http://192.168.170.122/cipher.frechinz.bin
    
    # Déchiffrer le chiffré de mon voisin
    openssl pkeyutl -decrypt -inkey rsa_keys_cyphered.pem -in cipher.frechinz.bin -out clair.roxane.txt   -pkeyopt rsa_padding_mode:pkcs1
    
    # Afficher le message décripté
    cat clair.roxane.txt 
    ```
    
    — **= ou ≠ ?**
    
    Les deux messages chiffrés **diffèrent**. 
    
    C’est **normal** : le padding **probabiliste** incorpore de l’**aléa** → un **même message** produit **des chiffrés différents**.
    

### Question 12

> *Lire dans la page de manuel de s_client le rôle de l’option -showcerts. Expliquer le rôle de cette option. Après avoir parcouru le résultat de la commande s_client , indiquer le nombre de certificats qui ont été envoyés par le serveur.*
> 
- **Réponse**
    
    — **Commandes**
    
    ```bash
    # Connexion à un site distant
    openssl s_client -showcerts -connect www.univ-grenoble-alpes.fr:443 </dev/null
    
    # Compter les blocs PEM
    openssl s_client -showcerts \
      -connect www.univ-grenoble-alpes.fr:443 \
      -servername www.univ-grenoble-alpes.fr </dev/null \
    | grep -c "BEGIN CERTIFICATE"
    
    # Extraction automatique du certificat
    openssl s_client -showcerts \
      -connect www.univ-grenoble-alpes.fr:443 \
      -servername www.univ-grenoble-alpes.fr </dev/null \
    | awk 'BEGIN{b=0}
           /BEGIN CERTIFICATE/{b=1; f="cert0.pem"}
           b{print > f}
           /END CERTIFICATE/{exit}'
    
    # Affichage lisible
    openssl x509 -in cert0.pem -noout -text
    ```
    
    — **Rôle de l’option**
    
    L’option `-showcerts` affiche **toute la chaîne** de certificats **présentée par le serveur** (feuille *et* intermédiaires) en **PEM**, pas seulement le certificat serveur.
    
    — **Nombre certificats**
    
    Il y a plusieurs certificats envoyés par le serveur (au moins **1 feuille + ≥1 intermédiaire(s)**).
    
    Un nombre exact ne peut pas être donné car le nombre exact peut varier dans le temps selon la chaîne Sectigo/USERTrust du site.
    

### Question 13

> *Que signifie le x509 dans la commande saisie ? Quel est le sujet du certificat ? Expliquer complètement la notation utilisée dans le sujet (C=FR, ST=Auvergne…). Que signifie CN ? Quel est l’organisme qui a délivré le certificat ?*
> 
- **Réponse**
    
    — **Signifaication x509**
    
    `x509` = format **certificat numérique** défini par l’**ITU-T X.509** (conteneur ASN.1/DER pour identité, clé publique, extensions, signature). La commande `openssl x509` **lit/affiche** (et peut convertir) un certificat X.509.
    
    — **Sujet du certificat**
    
    D’après la sortie : `C=FR, ST=Auvergne-Rhône-Alpes, O=Université Grenoble Alpes, CN=*.univ-grenoble-alpes.fr`
    
    — **Notation du sujet**
    
    - `DN` = **Distinguished Name**
    - `C` = **Country** (pays) → `FR`
    - `ST` = **State/Province** → `Auvergne-Rhône-Alpes`
    - `L` = **Locality** (ville) → (non indiqué ici dans la ligne montrée)
    - `O` = **Organization** → `Université Grenoble Alpes`
    - `OU` = **Organizational Unit** (unité) → (non indiqué ici)
    - `CN` = **Common Name** → `.univ-grenoble-alpes.fr` (nom principal, souvent FQDN ; aujourd’hui la vérification se fait surtout via **SAN**)
    
    — **Signification CN**
    
    **`CN` = Common Name** : nom commun de l’entité (pour un serveur, **nom DNS** — ici un **wildcard** `*.`).
    
    — **Organisme émetteur**
    
    La ligne `i:` indique l’**autorité de certification** qui a **signé** le certificat : `C=GB, ST=Greater Manchester, L=Salford, O=Sectigo Limited, CN=Sectigo RSA Organization Validation Secure Server CA`
    

### Question 14

> *Que représente le « s », le « i » ?*
> 
- **Réponse**
    
    — **Signification s**
    
    `s:` = **subject** → **le sujet** du certificat (l’identité certifiée)
    
    → `s:C=FR, ST=Auvergne-Rhône-Alpes, O=Université Grenoble Alpes, CN=*.univ-grenoble-alpes.fr`
    
    — **Signification i**
    
    `i:` = **issuer** → **l’émetteur** du certificat (l’autorité qui l’a signé)
    
    → `i:C=GB, O=Sectigo Limited, CN=Sectigo RSA Organization Validation Secure Server CA`
    

### Question 15

> *On analyse le contenu du certificat de [www.univ-grenoble-alpes.fr](http://www.univ-grenoble-alpes.fr/). Quelle partie d'une clé RSA, le certificat contient-il ? Quels algorithmes ont été utilisés pour signer le certificat ? Que contient l’attribut CN présent dans le « sujet » ? Quel attribut contient les autres noms de machine pour lequel le certificat peut être utilisé ? Quelle est la durée de validité du certificat ? Quel est l'utilité du lien pointant vers un fichier .crl ?*
> 
- **Réponse**
    
    — **Partie clé RSA**
    
    Le certificat contient la **clé publique** du sujet (**SubjectPublicKeyInfo**) :
    
    - **Modulus n**
    - **Public exponent e**
    
    — **Algorithmes utilisés**
    
    - **Public Key Algorithm** : `rsaEncryption` (ex. 2048 bits)
    - **Signature Algorithm** : `sha256WithRSAEncryption` *(aussi affiché comme `RSA-SHA256`)*
    
    — **Attribut CN**
    
    Le **nom principal** du certificat, ici typiquement `*.univ-grenoble-alpes.fr` (wildcard).
    
    — **Attribut autres noms de machine**
    
    Les **autres FQDN** (ex. `www.univ-grenoble-alpes.fr`, etc.) sont dans **Subject Alternative Name (SAN)**.
    
    — **Durée de validité**
    
    Champs **`Not Before`** et **`Not After`** (dates UTC) dans le certificat, visibles via :
    
    ```bash
    openssl x509 -in cert0.pem -noout -dates
    ```
    
    — **Utilité lien**
    
    Indique où récupérer la **liste de révocation** de l’AC. Le client peut télécharger la **CRL** pour vérifier que le certificat **n’a pas été révoqué** (perte de clé, compromission, etc.).
    

### Question 16

> *Par qui le certificat de [www.univ-grenoble-alpes.fr](http://www.univ-grenoble-alpes.fr/) a-t-il été signé ? Soit E l’algorithme de chiffrement RSA, donner la formule utilisée pour calculer la signature présente dans le certificat de [www.univ-grenoble-alpes.fr](http://www.univ-grenoble-alpes.fr/) .*
> 
- **Réponse**
    
    — **Signataire**
    
    `Issuer` = Sectigo Limited, CN = Sectigo RSA Organization Validation Secure Server CA
    
    — **Formule**
    
    On signe la partie **TBS** (*to-be-signed*) du certificat :
    
    $$
    signature = E_{K_{PRIV_{Issuer}}}(H(TBS))=(EMSA\_PKCS_1\_v_1\_5(H(TBS)))^{d_{CA}}mod(n_{CA})
    $$
    

### Question 17

> *Afficher (ou télécharger) le certificat de la CA qui a délivré le certificat de de [www.univ-grenoble-alpes.fr](http://www.univ-grenoble-alpes.fr/). Relever le sujet/objet de ce certificat. Quelle est la taille de la clé publique présente dans ce certificat ? Par quelle CA ce certificat a-t-il été signé ?*
> 
- **Réponse**
    
    — **Commandes**
    
    ```bash
    # Trouver le CA Issuer
    openssl x509 -in cert1.pem -noout -text | sed -n '/Authority Information Access/,/X509v3/p'
    
    # Télécharger le .cer
    curl -o ca_intermediate.cer "http://GEANT.crt.sectigo.com/GEANTOVRSACA4.crt"
    
    # Convertir en PEM
    openssl x509 -inform DER -in ca_intermediate.cer -out ca_intermediate.pem
    
    # Extraire toute la chaine depuis s_client
    openssl s_client -showcerts \
      -connect www.univ-grenoble-alpes.fr:443 \
      -servername www.univ-grenoble-alpes.fr </dev/null \
    | awk 'BEGIN{n=0; p=0}
           /BEGIN CERTIFICATE/{p=1; n++; f=sprintf("cert%d.pem", n)}
           p{print > f}
           /END CERTIFICATE/{p=0}'
    
    # Afficher les infos (sujet, signataire, dates, taille) de chaque cert.
    for c in cert*.pem; do
      echo "==> $c"
      openssl x509 -in "$c" -noout -subject -issuer -dates
      openssl x509 -in "$c" -noout -text | grep -m1 "Public-Key"
    done
    ```
    
    — **Sujet du certificat**
    
    Le sujet du certificat de la CA émettrice est : `C=NL, O=GEANT Vereniging, CN=GEANT OV RSA CA 4`
    
    — **Taille clé publique**
    
    La clé publique de cette CA fait **4096 bit.**
    
    — **CA Signataire**
    
    Le certificat de cette CA a été **signé par** : `C=US, ST=New Jersey, L=Jersey City, O=The USERTRUST Network, CN=USERTrust RSA Certification Authority`
    

### Question 18

> *Pour chaque certificat de niveau n, vérifier rapidement qu’il contient les informations nécessaires pour valider le certificat de niveau n-1. On s’intéresse au certificat de dernier niveau (lorsque j’ai effectué la manipulation, il s’agissait du niveau n2). Quel certificat permet de valider ce certificat ? Où se trouve-t-il ?*
> 
- **Réponse**
    
    — **Commandes**
    
    ```bash
    # Vérification chaîne n-1 -> n
    for c in cert*.pem; do
      echo "==> $c"
      openssl x509 -in "$c" -noout -subject -issuer \
        -ext basicConstraints -ext keyUsage -ext authorityKeyIdentifier -ext subjectKeyIdentifier
    done
    
    # Identifier le nom de la racine
    openssl x509 -in cert2.pem -noout -issuer
    
    # Installer la bibliothèque ca-certificates
    sudo dnf install -y ca-certificates
    
    # Générer le magasin extract
    sudo update-ca-trust
    
    # Vérifier la présence du bundle trusted
    ls -l /etc/pki/ca-trust/extracted/openssl/ca-bundle.trust.crt
    
    # Extraire le bloc du bundle qui contient ce nom
    BUNDLE="/etc/pki/ca-trust/extracted/openssl/ca-bundle.trust.crt"
    CN_ROOT="USERTrust RSA Certification Authority"
    
    awk -v cn="$CN_ROOT" '
      BEGIN{RS="-----END TRUSTED CERTIFICATE-----\n"; ORS=RS}
      index($0, cn){ print $0 > "root-ca1.pem" }
    ' "$BUNDLE"
    
    # Obtenir la taille de la clé
    openssl x509 -in root-ca1.pem -noout -text | grep -m1 "Public-Key"
    ```
    
    — **Vérification n-1 → n**
    
    Pour chaque `certN.pem`, le **Issuer(cert N-1)** doit **égaler** le **Subject(cert N)** et les **extensions CA** doivent être cohérentes :
    
    - **Feuille** : `basicConstraints: CA:FALSE`
    - **CA intermédiaire** : `CA:TRUE`, `keyCertSign` présent
    - **AKI(cert n-1) == SKI(cert n)** pour la cohérence des clés
    
    — **Certificat de dernier niveau** 
    
    - S’il s’agit du **root** : `Subject == Issuer` (auto-signé), `CA:TRUE`.
        
        → Il est **validé** par le **magasin de confiance** du système (pas par un autre cert envoyé par le serveur).
        
    - Le root se trouve : `/etc/pki/ca-trust/extracted/openssl/ca-bundle.trust.crt`
    
    — **CA Racine**
    
    - **Racine auto-signée** : `subject == issuer` → c’est bien la **root CA**.
    - **Taille de clé** : `Public-Key: (4096 bit)` → clé racine **4096 bits**.
    - **Validité** : `2010-02-01` → `2038-01-18`.
    

### Question 19

> *Comparer les champs subject et issuer. Qu’en déduisez-vous ? Donnez la formule qui a permis de générer la signature de ce certificat ? Comment s’appelle ce type de certificat ?*
> 
- **Réponse**
    
    — **Suject & Issuer**
    
    - Pour le **certificat racine** extrait (`root-ca1.pem`) :
        
        `subject == issuer` → **auto-signé**.
        
    - Pour un **intermédiaire** ou le **certificat serveur** :
        
        `subject ≠ issuer` → **signé par** l’AC au niveau supérieur.
        
    
    — **Formule signature**
    
    On signe la partie **TBS** (*to-be-signed*) du certificat :
    
    $signature=(EMSA\_PKCS_1\_v_1\_5(H(TBS)))^{d_{issuer}}mod(n_{issuer})$
    
    où $H=SHA-256$, et $d_{issuer}$ la clé privée de l’émetteur.
    
    — **Type certificat**
    
    Comme `subject == issuer` cela signifie que c’est un **certificat racine auto-signé.**
    
    — **Vérification**
    
    Avec l’accès au certificat depuis un navigateur, on peut bien comparer et vérifier que les informations sur le CA Racine disponible en ligne sont bien les mêmes que celles obtenues depuis nos VM.
    

### Question 20

> *Quelle est le type de clé utilisée ? Quelle est la taille de la clé ? Quelle courbe est utilisée ? Quelle est la durée de validité ? Qu’est-ce qui vous permet de dire qu’il s’agit d’un certificat
« racine » ou auto-signé ? Pour quels « X509v3 Key Usage » cette autorité de certification peut-elle être utilisée ?*
> 
- **Réponse**
    
    — Commandes
    
    ```bash
    # Se placer sur la CA Racine
    ssh camanager@192.168.170.178
    cd /home/camanager/ca
    ls -l
    
    # Trouver où sont le certificat et la clé
    grep -nE '^\s*(dir|certificate|private_key)\s*=' openssl.cnf
    
    # Afficher le certificat de la CA
    openssl x509 -in certs/ca.cert.pem -noout -subject -issuer -dates -fingerprint -sha256
    
    # Afficher la clé privée de la CA
    openssl ec  -in private/ca.key.pem  -text -noout
    
    # Afficher les usages de la clé X509v3
    openssl x509 -in certs/ca.cert.pem -noout -text | sed -n '/X509v3 Basic Constraints/,+3p'
    openssl x509 -in certs/ca.cert.pem -noout -text | sed -n '/X509v3 Key Usage/,+1p'
    ```
    
    — **Infos demandées**
    
    - Type clé : **EC** (id-ecPublicKey)
    - Taille clé : **256 bits**
    - Courbe : **prime256v1** (**NIST P-256**)
    - Durée de validité : ****
        - `Not Before = Nov 12 12:43:56 2025 GMT`
        - `Not After = Nov 7 12:43:56 2045 GMT`
    - Type certificat : `subject == issuer` donc **auto-signé** (racine)
    
    — **Usages autorisés clé X509v3**
    
    Pour une CA racine, on attend **au minimum** : Certificate Sign et CRL Sign.
    

### Question 21

> *Quelle valeur avez-vous mise dans le paramètre dir de la section CA_default ? Dans quel dossier et sous quel nom la clé privée de la CA devra-t-elle être stockée ? Dans quel dossier et sous quel nom le certificat de la CA devra-t-il être stocké ?*
> 
- **Réponse**
    
    — **Commandes**
    
    ```bash
    # /!\ à bien revenir sur sa propre VM
    
    # Créer l'arborescence
    mkdir -p /home/etudiant/ca
    cd /home/etudiant/ca
    mkdir certs crl csr newcerts private
    chmod 700 private
    touch index.txt
    echo 1000 > serial
    echo 1000 > crlnumber
    
    # Créer la clé chiffrée en RSA 3072
    openssl genpkey \
      -algorithm RSA \
      -aes128 \
      -pkeyopt rsa_keygen_bits:3072 \
      -out private/intermediate.key.pem
    
    chmod 600 private/intermediate.key.pem
    
    # Vérifier le type de clé
    openssl rsa -in private/intermediate.key.pem -noout -text
    ```
    
    — **Paramétrage dir**
    
    Dans [CA_default] j’ai mis : `dir = /home/etudiant/ca`
    
    — **Clé privée CA**
    
    - Nom donné : `$dir/private/intermediate.key.pem`
    - Dossier stockage : `/home/etudiant/ca/private/intermediate.key.pem`
    
    — **Certificat CA**
    
    - Nom donné : `$dir/certs/intermediate.cert.pem`
    - Dossier stockage : `/home/etudiant/ca/certs/intermediate.cert.pem`

### Question 22

> *Relever la commande saisie pour créer la clé.*
> 
- **Réponse**
    
    — **Commandes**
    
    ```bash
    # Créer la clé chiffrée en RSA 3072
    openssl genpkey \
      -algorithm RSA \
      -aes128 \
      -pkeyopt rsa_keygen_bits:3072 \
      -out private/intermediate.key.pem
    
    # Générer une demande de certificat
    openssl req -config /home/etudiant/ca/openssl.cnf -new -sha256 \
      -key /home/etudiant/ca/private/intermediate.key.pem \
      -out /home/etudiant/ca/csr/intermediate.csr.pem \
      -subj "/C=FR/ST=Savoie/L=Chambery/O=TP Sécurité/CN=RA bouvelor"
    ```
    

### Question 23

> *On constate que la demande de certificat contient déjà une signature. Pourquoi est-ce que la présence de cette signature peut être qualifiée d’incongru ? Rechercher sur Internet quel est l’intérêt de cette signature.*
> 
- **Réponse**
    
    — Commandes
    
    ```bash
    # Afficher la CSR en texte
    openssl req -in /home/etudiant/ca/csr/intermediate.csr.pem -noout -tex
    
    # Déposer la CSR sur la CA
    ssh camanager@192.168.170.178
    cd /home/camanager/ca
    nano csr/bouvelor.csr.pem
    # --> coller le PEM de la VM
    
    # Signer la CSR avec la CA racine
    cd /home/camanager/ca
    openssl ca -config openssl.cnf -extensions v3_intermediate_ca \
      -days 3650 -notext -md sha256 \
      -in csr/bouvelor.csr.pem \
      -out certs/bouvelor.cert.pem
     
    # Vérifier le certificat émis
    openssl x509 -in certs/bouvelor.cert.pem -noout -subject -issuer -dates
     
    # Afficher le PEM de la CA Racine
    cat certs/bouvelor.cert.pem
     
    # --------------------------
    # Sur la VM étudiant
    cd /home/etudiant/ca
    cat > certs/intermediate.cert.pem <<'EOF'
    -----BEGIN CERTIFICATE-----
    ... COLLE ICI LE CERTIFICAT INTERMÉDIAIRE SIGNÉ ...
    -----END CERTIFICATE-----
    EOF
    
    # Vérifier les infos
    openssl x509 -in certs/intermediate.cert.pem -noout -subject -issuer -dates
    ```
    
    — **Certificat déjà signé**
    
    Cela peut paraître incongru en apparence : on demande un **certificat signé par la CA**, mais la **CSR (Certificate Signing Request)** contient **déjà une signature**.
    
    — **Intérêt de cette signature**
    
    - **Preuve de possession** (*Proof of Possession*) : prouve à la CA que le demandeur **détient bien la clé privée** correspondant à la **clé publique** incluse dans la CSR.
    - **Intégrité / authenticité** : empêche de **modifier** les champs de la CSR (DN, extensions, clé publique) sans invalider la signature.
    - **Lien identité ↔ clé** : la CA peut vérifier la signature **avec la clé publique** contenue dans la CSR → cohérence du couple clé.
    
    ⇒ la CSR est **signée par le demandeur** ; le **certificat final** sera **signé par la CA**.
    
    — **CSR**
    
    La CSR est **signée par le demandeur** : cela prouve la **possession de la clé privée** et garantit l’**intégrité** de la requête. La CA signe ensuite le **certificat** résultant.
    

### Question 24

> *Sur quelle machine est-il pertinent de générer la clé de chiffrement asymétrique qui sera utilisée par le serveur ?*
> 
- **Réponse**
    
    Il est impératif de générer la clé privée **directement sur la machine qui l'utilisera**, c'est-à-dire le serveur `tls-serv-votre_login`.
    
    — **Justification**
    
    La clé privée est l'élément le plus sensible. Elle ne doit **jamais quitter** la machine sur laquelle elle est utilisée. En la générant sur le serveur lui-même, vous minimisez les risques de compromission qui pourraient survenir lors d'un transfert. Seule la demande de signature de certificat (le fichier .csr), qui contient la clé publique et les informations d'identité, doit être transmise à l'autorité de certification (CA) pour être signée.
    
    — **Commandes de création**
    
    1. **Génération de la clé privée du serveur (2048 bits) :**
        
        ```bash
        sudo openssl genrsa -out /etc/pki/tls/private/serveur_http.pem 2048
        
        ```
        
    2. **Création de la demande de signature de certificat (CSR) :**
        
        En se basant sur l'énoncé (login `frechinz`, entreprise `Canut frechinz inc`, etc.), la commande pour créer le `.csr` est :
        
        ```bash
        sudo openssl req -new \-key /etc/pki/tls/private/serveur_http.pem \-out serveur_http.csr.pem \-subj "/C=FR/ST=Rhone/L=Lyon/O=Canut frechinz inc/CN=www.frechinz.fr" \-addext "subjectAltName = DNS:www.frechinz.fr, DNS:dev.frechinz.fr"
        ```
