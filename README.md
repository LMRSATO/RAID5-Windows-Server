<div align="center">

# RAID 5 en Windows Server Core

### Tres discos que trabajan como uno y sobreviven si uno se rompe

![Windows Server](https://img.shields.io/badge/Windows_Server_Core_2022-0078D4?style=for-the-badge)
![RAID 5](https://img.shields.io/badge/RAID_5-E57000?style=for-the-badge)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white)
![Hyper-V](https://img.shields.io/badge/Hyper--V-5E5E5E?style=for-the-badge)

![Ciclo](https://img.shields.io/badge/2º_ASIR-Digitech_FP-1f3864?style=flat-square)
![Módulo](https://img.shields.io/badge/Módulo-ASO-4d97ff?style=flat-square)
![Estado](https://img.shields.io/badge/Estado-Completado-2ea44f?style=flat-square)

**[Ver informe completo (PDF)](Informe_RAID5.pdf)**

</div>

---

## En pocas palabras

Los discos duros, donde se guardan los archivos, a veces se rompen. Si una empresa lo guarda todo en un solo disco y ese disco falla, lo pierde todo.

**RAID 5** junta varios discos para que funcionen como uno solo y, además, **aguanta que uno se rompa sin perder nada**.

> **Ejemplo:** tres amigos se reparten las páginas de un cuaderno importante. Cada uno guarda sus páginas y además una "pista" que permite reconstruir las de los otros. Si uno pierde su parte, los otros dos pueden rehacerla. A esa pista se le llama **paridad**.

---

## Qué hice

| Paso | Detalle |
|---|---|
| **Servidor** | Windows Server Core: una versión de Windows sin ventanas ni ratón, que se maneja escribiendo órdenes |
| **Discos** | Conecté 3 discos virtuales de 5 GB (no existen físicamente, viven dentro de mi ordenador) |
| **RAID 5** | Uní los tres en un solo disco con la letra **R:** |
| **A distancia** | Lo hice todo desde otro ordenador, como un técnico que gestiona servidores sin estar delante de ellos |
| **Comprobación** | Abrí la herramienta gráfica de discos de Windows 11 y el disco R: aparecía como RAID 5 y en estado **Correcto** |

---

## Resultado

| Dato | Valor |
|---|---|
| Discos usados | 3 × 5 GB |
| Espacio total que suman | 15 GB |
| Espacio realmente disponible | **≈ 10 GB** |
| Discos que pueden fallar sin perder datos | **1** |

> **¿Por qué 10 GB y no 15?** Porque el equivalente a un disco entero se usa para guardar las pistas de recuperación. Es el precio de la seguridad.

![Resultado](https://img.shields.io/badge/Volumen_R:-Correcto-2ea44f?style=for-the-badge)

---

## Problemas que tuve y cómo los resolví

| Problema | Solución |
|---|---|
| Una herramienta se cerraba sola al usarla a distancia | Le mandé todas las órdenes juntas de una vez, en lugar de paso a paso |
| El disco estaba creado pero no aparecía | Le faltaban el formato y la letra, como un cajón nuevo sin etiqueta |
| El otro ordenador no veía los discos del servidor | El cortafuegos (el "portero" de la red) lo bloqueaba y le di permiso |

---

## Para qué sirve en la vida real

Hospitales, bancos, tiendas online y cualquier empresa que no puede permitirse perder datos usan sistemas así para que **una avería no se convierta en un desastre**.

> Este disco se usa después en el proyecto de **[Cuotas de disco](https://github.com/LMRSATO/Cuotas-de-disco-Windows-Server)**.

---

<div align="center">

**Lautaro Rojas** · Técnico en ASIR (en formación) · Málaga

[![Email](https://img.shields.io/badge/Escríbeme-lmr.lautaro@hotmail.com-0078D4?style=for-the-badge&logo=microsoftoutlook&logoColor=white)](mailto:lmr.lautaro@hotmail.com)

</div>
