Flujo de Trabajo: Material Criptográfico Fabric 3.x

# Paso a Paso para Generar Material Criptográfico con Fabric-CA en Fabric 3.x

Basado en tu arquitectura propuesta, aquí tienes el proceso completo para generar el material criptográfico usando Fabric-CA:

## 1. Preparación del Entorno

```bash
# Crear estructura de directorios
mkdir -p fabric-ca/{orderer,org1,org2,org3}/config
mkdir -p crypto-config/{ordererOrganizations,peerOrganizations}
```

## 2. Configuración de Fabric-CA Servers

### Para el Orderer (`fabric-ca/orderer/config/fabric-ca-server-config.yaml`)

```yaml
version: 3.0
port: 7054
debug: false
crlsizelimit: 512000
tls:
  enabled: true
  certfile: tls-cert.pem
  keyfile: tls-key.pem

ca:
  name: ca-orderer
  keyfile: ca-key.pem
  certfile: ca-cert.pem
  chainfile: chain-cert.pem

crl:
  expiry: 24h

registry:
  maxenrollments: -1
  identities:
     - name: admin
       pass: adminpw
       type: client
       affiliation: ""
       attrs:
          hf.Registrar.Roles: "*"
          hf.Registrar.DelegateRoles: "*"
          hf.Revoker: true
          hf.IntermediateCA: true
          hf.GenCRL: true

affiliations:
  acme.com:
    - department1
    - department2

csr:
  cn: ca-orderer
  names:
    - C: US
      ST: California
      L: San Francisco
      O: acme.com
      OU: Orderer
  hosts:
    - localhost
    - orderer.acme.com
    - 127.0.0.1
  ca:
    expiry: 131400h
    pathlength: 1
```

### Para Org1 (`fabric-ca/org1/config/fabric-ca-server-config.yaml`)
```yaml
version: 3.0
port: 7054
# ... (similar al anterior, cambiando)
ca:
  name: ca-org1
affiliations:
  org1.acme.com:
    - department1
csr:
  cn: ca-org1
  names:
    - O: org1.acme.com
      OU: peer
  hosts:
    - localhost
    - peer0.org1.acme.com
    - 127.0.0.1
```

## 3. Iniciar los Servidores Fabric-CA

```bash
docker-compose -f docker-compose-ca.yaml up -d
```

## 4. Generación del Material Criptográfico

### 4.1 Configuración del Orderer

```bash
# Enroll del admin del orderer
fabric-ca-client enroll -u https://admin:adminpw@localhost:7054 --caname ca-orderer --tls.certfiles ${PWD}/fabric-ca/orderer/config/tls-cert.pem

# Registrar identidad del orderer
fabric-ca-client register --caname ca-orderer --id.name orderer --id.secret ordererpw --id.type orderer --tls.certfiles ${PWD}/fabric-ca/orderer/config/tls-cert.pem

# Generar MSP del orderer
fabric-ca-client enroll -u https://orderer:ordererpw@localhost:7054 --caname ca-orderer -M ${PWD}/crypto-config/ordererOrganizations/acme.com/orderers/orderer.acme.com/msp --csr.hosts orderer.acme.com --csr.hosts localhost --tls.certfiles ${PWD}/fabric-ca/orderer/config/tls-cert.pem
```

### 4.2 Configuración de Org1 (repetir para Org2 y Org3)

```bash
# Enroll del admin de Org1
fabric-ca-client enroll -u https://admin:adminpw@localhost:7055 --caname ca-org1 --tls.certfiles ${PWD}/fabric-ca/org1/config/tls-cert.pem

# Registrar identidad del peer
fabric-ca-client register --caname ca-org1 --id.name peer0 --id.secret peer0pw --id.type peer --tls.certfiles ${PWD}/fabric-ca/org1/config/tls-cert.pem

# Registrar usuario admin
fabric-ca-client register --caname ca-org1 --id.name admin --id.secret adminpw --id.type admin --tls.certfiles ${PWD}/fabric-ca/org1/config/tls-cert.pem

# Registrar usuario cliente
fabric-ca-client register --caname ca-org1 --id.name user1 --id.secret user1pw --id.type client --tls.certfiles ${PWD}/fabric-ca/org1/config/tls-cert.pem

# Generar MSP del peer
fabric-ca-client enroll -u https://peer0:peer0pw@localhost:7055 --caname ca-org1 -M ${PWD}/crypto-config/peerOrganizations/org1.acme.com/peers/peer0.org1.acme.com/msp --csr.hosts peer0.org1.acme.com --csr.hosts localhost --tls.certfiles ${PWD}/fabric-ca/org1/config/tls-cert.pem

# Generar MSP del usuario admin
fabric-ca-client enroll -u https://admin:adminpw@localhost:7055 --caname ca-org1 -M ${PWD}/crypto-config/peerOrganizations/org1.acme.com/users/Admin@org1.acme.com/msp --tls.certfiles ${PWD}/fabric-ca/org1/config/tls-cert.pem

# Generar MSP del usuario cliente
fabric-ca-client enroll -u https://user1:user1pw@localhost:7055 --caname ca-org1 -M ${PWD}/crypto-config/peerOrganizations/org1.acme.com/users/User1@org1.acme.com/msp --tls.certfiles ${PWD}/fabric-ca/org1/config/tls-cert.pem
```

## 5. Configuración de NodeOUs

Para cada organización, crear el archivo `config.yaml` en el directorio MSP:

```bash
# Para el orderer
echo "NodeOUs:
  Enable: true
  ClientOUIdentifier:
    Certificate: cacerts/localhost-7054-ca-orderer.pem
    OrganizationalUnitIdentifier: client
  PeerOUIdentifier:
    Certificate: cacerts/localhost-7054-ca-orderer.pem
    OrganizationalUnitIdentifier: peer
  AdminOUIdentifier:
    Certificate: cacerts/localhost-7054-ca-orderer.pem
    OrganizationalUnitIdentifier: admin
  OrdererOUIdentifier:
    Certificate: cacerts/localhost-7054-ca-orderer.pem
    OrganizationalUnitIdentifier: orderer" > ${PWD}/crypto-config/ordererOrganizations/acme.com/msp/config.yaml

# Para Org1 (similar para Org2 y Org3)
echo "NodeOUs:
  Enable: true
  ClientOUIdentifier:
    Certificate: cacerts/localhost-7055-ca-org1.pem
    OrganizationalUnitIdentifier: client
  PeerOUIdentifier:
    Certificate: cacerts/localhost-7055-ca-org1.pem
    OrganizationalUnitIdentifier: peer
  AdminOUIdentifier:
    Certificate: cacerts/localhost-7055-ca-org1.pem
    OrganizationalUnitIdentifier: admin" > ${PWD}/crypto-config/peerOrganizations/org1.acme.com/msp/config.yaml
```

## 6. Generación de Certificados TLS

```bash
# Para el orderer
fabric-ca-client enroll -u https://orderer:ordererpw@localhost:7054 --caname ca-orderer -M ${PWD}/crypto-config/ordererOrganizations/acme.com/orderers/orderer.acme.com/tls --enrollment.profile tls --csr.hosts orderer.acme.com --csr.hosts localhost --tls.certfiles ${PWD}/fabric-ca/orderer/config/tls-cert.pem

# Para Org1 (similar para Org2 y Org3)
fabric-ca-client enroll -u https://peer0:peer0pw@localhost:7055 --caname ca-org1 -M ${PWD}/crypto-config/peerOrganizations/org1.acme.com/peers/peer0.org1.acme.com/tls --enrollment.profile tls --csr.hosts peer0.org1.acme.com --csr.hosts localhost --tls.certfiles ${PWD}/fabric-ca/org1/config/tls-cert.pem
```

## 7. Organización de Certificados

Para cada entidad, copiar los certificados TLS a la ubicación correcta:

```bash
# Ejemplo para el orderer
cp ${PWD}/crypto-config/ordererOrganizations/acme.com/orderers/orderer.acme.com/tls/tlscacerts/* ${PWD}/crypto-config/ordererOrganizations/acme.com/orderers/orderer.acme.com/tls/ca.crt
cp ${PWD}/crypto-config/ordererOrganizations/acme.com/orderers/orderer.acme.com/tls/signcerts/* ${PWD}/crypto-config/ordererOrganizations/acme.com/orderers/orderer.acme.com/tls/server.crt
cp ${PWD}/crypto-config/ordererOrganizations/acme.com/orderers/orderer.acme.com/tls/keystore/* ${PWD}/crypto-config/ordererOrganizations/acme.com/orderers/orderer.acme.com/tls/server.key
```

## 8. Verificación Final

La estructura final debería ser similar a:

```
crypto-config/
├── ordererOrganizations
│   └── acme.com
│       ├── msp
│       ├── orderers
│       │   └── orderer.acme.com
│       │       ├── msp
│       │       └── tls
│       ├── tlsca
│       └── users
└── peerOrganizations
    ├── org1.acme.com
    │   ├── msp
    │   ├── peers
    │   │   └── peer0.org1.acme.com
    │   │       ├── msp
    │   │       └── tls
    │   ├── tlsca
    │   └── users
    ├── org2.acme.com
    └── org3.acme.com
```

Este proceso genera un material criptográfico completo y listo para producción, con todas las identidades necesarias y la estructura NodeOUs que especificaste en tu configuración inicial.