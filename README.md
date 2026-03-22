# 📜 Starknet Contracts V1

Bienvenido a Starknet Contracts V1. Este repositorio contiene smart contracts desarrollados en Cairo 2.x+ y empaquetados usando scarb.

Esta guía te llevará paso a paso por el proceso de configuración segura, compilación, declaración y despliegue (deploy) de los contratos en la red de pruebas Starknet Sepolia.

## 🛠 Prerrequisitos

Asegúrate de tener instaladas las siguientes herramientas:

- **Scarb:** El gestor de paquetes y compilador de Cairo.
- **Starkli:** CLI ultrarrápida para interactuar con Starknet.
- Una cuenta en **Alchemy** o **Infura** para obtener un endpoint RPC de Starknet Sepolia.
- Una wallet de Starknet (**Argent X** o **Braavos**) desplegada en Sepolia, con saldo en STRK o ETH para pagar el gas (Starknet Faucet).

## ⚙️ Paso 1: Configuración del Entorno Local (`.env`)

Por seguridad, utilizaremos rutas globales fuera del proyecto para almacenar nuestras credenciales. Primero, configuraremos las variables de entorno.

1. Clona el repositorio y entra a la carpeta:

```bash
git clone https://github.com/BeyonderCrypto/starknet-contracts-v1.git
cd starknet-contracts-v1
```

2. Crea un archivo `.env` en la raíz del proyecto con el siguiente contenido. Asegúrate de reemplazar `TU_API_KEY`:

```bash
# Endpoint RPC (Ej. Alchemy en la red Sepolia)
export STARKNET_RPC="https://starknet-sepolia.g.alchemy.com/starknet/version/rpc/v0_8/TU_API_KEY"

# Rutas ABSOLUTAS a tus archivos de configuración de Starkli (Fuera del proyecto)
export STARKNET_ACCOUNT="$HOME/.starkli-wallets/deployer/sepolia_account.json"
export STARKNET_KEYSTORE="$HOME/.starkli-wallets/deployer/sepolia_keystore.json"
```

¡**CRÍTICO**! Carga las variables en tu sesión de terminal actual:

```bash
source .env
```

## 🔐 Paso 2: Creación Segura de la Wallet (Starkli)

Ahora que tenemos las rutas y el RPC en nuestro entorno, generaremos los archivos físicos de la wallet de forma segura en nuestro directorio `HOME`.

### 2.1 Crear el directorio global seguro

```bash
mkdir -p ~/.starkli-wallets/deployer
```

### 2.2 Generar el Keystore encriptado

Este comando te pedirá tu clave privada (*private key*) y luego te pedirá crear una contraseña para encriptar el archivo:

```bash
starkli signer keystore from-key ~/.starkli-wallets/deployer/sepolia_keystore.json
```

### 2.3 Generar el Account Descriptor (Fetch)

Descargamos los datos de configuración de tu wallet directamente de la blockchain. Reemplaza `<TU_DIRECCION_PUBLICA>` con tu address (`0x0...`):

```bash
starkli account fetch <TU_DIRECCION_PUBLICA> --output ~/.starkli-wallets/deployer/sepolia_account.json --rpc $STARKNET_RPC
```

*(Como hicimos `source .env` en el Paso 1, a partir de ahora Starkli detectará tus credenciales automáticamente en los siguientes pasos).*

## 🏗 Paso 3: Compilación del Proyecto

Usaremos Scarb para compilar el código Cairo en los artefactos (archivos Sierra y CASM) compatibles con la Starknet Virtual Machine.

```bash
scarb build
```

Los archivos compilados se generarán dentro del directorio `target/dev/`.

## 🚀 Paso 4: Declarar los Contratos (Declare)

En Starknet, primero declaramos la "clase" del contrato para obtener su Class Hash y hacer que la red conozca nuestro código.

```bash
starkli declare target/dev/stark_contracts_NombreContrato.contract_class.json
```

*(Starkli te pedirá la contraseña que creaste en el paso 2.2).*

Guarda el **Class Hash** generado que aparece en tu terminal.

## 🌐 Paso 5: Despliegue (Deploy)

Ahora desplegaremos una "instancia" del contrato usando el Class Hash obtenido. Si tu constructor requiere argumentos, colócalos al final.

```bash
starkli deploy <CLASS_HASH> <ARG_1> <ARG_2>
```

¡Felicidades! Obtendrás el **Contract Address**. Esta es la dirección pública de tu contrato inteligente.

## 🔍 Visualizar en el Explorador de Bloques

Una vez desplegado tu contrato, puedes buscar el **Contract Address** que obtuviste en el explorador de bloques para ver los detalles de tu contrato y sus transacciones:

👉 [Voyager (Sepolia)](https://sepolia.voyager.online/)