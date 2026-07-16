# 🖥️ HTBMachines

Script desarrollado en **Bash** para consultar información de máquinas de **Hack The Box** utilizando la base de datos de **S4vitar's Machine Resolutions** disponible en :contentReference[oaicite:0]{index=0}.

## ✨ Características

- 🔍 Buscar una máquina por nombre.
- 🌐 Buscar una máquina por dirección IP.
- 🎯 Filtrar máquinas por dificultad (Easy, Medium, Hard, Insane).
- 💻 Filtrar máquinas por sistema operativo (Linux o Windows).
- 🛠️ Buscar máquinas por Skill.
- ▶️ Obtener el enlace del walkthrough en YouTube.
- 🔄 Descargar y actualizar automáticamente la base de datos (`bundle.js`).

## 📦 Requisitos

- Bash
- curl
- awk
- grep
- sed
- column
- md5sum
- js-beautify
- sponge (moreutils)

## 🚀 Instalación

```bash
git clone https://github.com/wh4m1xz7/htbmachines.git
cd htbmachines
chmod +x htbmachines.sh
```

## 📥 Descargar o actualizar la base de datos

```bash
./htbmachines.sh -u
```

## 📖 Uso

Buscar por nombre:

```bash
./htbmachines.sh -m Blue
```

Buscar por IP:

```bash
./htbmachines.sh -i 10.10.10.40
```

Buscar por dificultad:

```bash
./htbmachines.sh -d Easy
```

Buscar por sistema operativo:

```bash
./htbmachines.sh -o Linux
```

Buscar por Skill:

```bash
./htbmachines.sh -s Active\ Directory
```

Obtener el enlace del walkthrough:

```bash
./htbmachines.sh -y Blue
```

Mostrar ayuda:

```bash
./htbmachines.sh -h
```

## 📁 Estructura

```
.
├── htbmachines.sh
└── README.md
```

## 📚 Fuente de datos

La información de las máquinas se obtiene desde el proyecto **S4vitar Machine's Resolutions**, que permite consultar máquinas por nombre, sistema operativo, dificultad, habilidades y otros filtros. :contentReference[oaicite:1]{index=1}

## 📄 Licencia

Este proyecto fue creado con fines educativos y de aprendizaje.
