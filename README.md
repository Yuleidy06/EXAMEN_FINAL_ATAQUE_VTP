# Ataque y Mitigación de VTP (VLAN Trunking Protocol)

**Estudiante:** Yuleidy Barrientos · **Matrícula:** 2022-0949
**Dominio VTP:** `ITLA-0949` · **Entorno:** GNS3 (IOSvL2 + Router c7200)

## 🎬 Video de la práctica
▶️ **Ver en YouTube:** https://youtu.be/l65tMpj2C0c

---

## 1. Propósito del laboratorio
Demostrar cómo un **switch no autorizado** puede explotar el protocolo **VTP** para
**borrar las VLANs de todo un dominio** y dejar a los usuarios sin comunicación, y cómo
aplicar los controles de seguridad que **neutralizan** ese ataque.

VTP sincroniza la base de datos de VLANs entre switches de un dominio y decide "quién
manda" solo por el **número de revisión**: el switch con la revisión más alta impone su
base de datos. Como VTP **no autentica** los anuncios por defecto, un atacante con revisión
mayor y la base vacía puede borrar las VLANs de la red (denegación de servicio en capa 2).

## 2. Topología
![Topología](EXAMEN_FINAL/topologia.png)

| Equipo | Rol |
|---|---|
| SW1-YULEIDY | Distribución / Servidor VTP |
| SW2-YULEIDY | Acceso — PC1 (VLAN 10) |
| SW3-YULEIDY | Acceso — PC2 (VLAN 20) |
| R1-YULEIDY | Enrutamiento entre VLANs (router-on-a-stick) |
| ROGUE | Switch no autorizado (atacante) |

## 3. Tabla de direccionamiento
Basado en la matrícula **2022-0949** (tercer octeto = `49`).

| Dispositivo | Interfaz | VLAN | IP | Máscara | Gateway |
|---|---|---|---|---|---|
| R1-YULEIDY | Fa0/0.10 | 10 | 10.10.49.1 | 255.255.255.0 | — |
| R1-YULEIDY | Fa0/0.20 | 20 | 10.20.49.1 | 255.255.255.0 | — |
| PC1 | NIC | 10 | 10.10.49.11 | 255.255.255.0 | 10.10.49.1 |
| PC2 | NIC | 20 | 10.20.49.11 | 255.255.255.0 | 10.20.49.1 |

| VLAN | Nombre | Segmento |
|---|---|---|
| 10 | USUARIOS10 | 10.10.49.0/24 |
| 20 | USUARIOS20 | 10.20.49.0/24 |

---

## 4. Antes del ataque
SW1 es servidor VTP y propaga las VLANs 10 y 20 a SW2/SW3. PC1 alcanza a PC2 → conectividad OK.

![Antes - SW1 con VLANs](EXAMEN_FINAL/antesdeataque.png)
![Antes - ping correcto](EXAMEN_FINAL/ex2.png)

## 5. El ataque
El switch **ROGUE** se une al dominio en modo server, forma un troncal y eleva su revisión
con la base de VLANs vacía:

```
ROGUE(config)# vtp domain ITLA-0949
ROGUE(config)# vtp mode server
ROGUE(config)# vlan 99
ROGUE(config-vlan)# no vlan 99
ROGUE(config)# no vlan 10
ROGUE(config)# no vlan 20
```

Al tener la **revisión más alta**, su base vacía se impone y **borra las VLANs 10 y 20** en
todo el dominio. Los usuarios pierden comunicación.

![Ataque - ROGUE borra las VLANs](EXAMEN_FINAL/ataquerogue.png)
![Ataque - ping falla](EXAMEN_FINAL/pingfalla.png)

## 6. La mitigación
Dos controles de **defensa en profundidad**:

**Control 1 — VTP transparente:**
```
switch(config)# vtp mode transparent
```
El switch deja de participar en VTP: ignora los anuncios y administra sus VLANs localmente
(revisión fija en 0), por lo que un atacante con revisión mayor ya no puede sobrescribirlas.

**Control 2 — Deshabilitar negociación de troncales (DTP):**
```
switch(config-if)# switchport mode access
switch(config-if)# switchport nonegotiate
```
Impide que un equipo forme un troncal automático, cerrando la vía del ataque.

![Después - SW1 en modo transparente](EXAMEN_FINAL/ex8.png)
![Después - VLANs de vuelta](EXAMEN_FINAL/ex11.png)

## 7. Comprobación
Se repite el ataque desde el ROGUE y **SW1 conserva las VLANs 10 y 20**: el modo
transparente ignora el anuncio. La comunicación PC1 ↔ PC2 se mantiene.

![Comprobación - ROGUE re-ataca](EXAMEN_FINAL/ex14.png)
![Comprobación - SW1 conserva las VLANs](EXAMEN_FINAL/ex15.png)
![Comprobación - ping estable](EXAMEN_FINAL/ex16.png)

## 8. Conclusión
VTP por defecto es vulnerable: un switch con revisión mayor borra las VLANs sin
credenciales. Con **modo transparente** y **nonegotiate** la red queda protegida y el mismo
ataque deja de tener efecto. Alternativa en producción: **VTPv3 con contraseña de dominio**.

---
*Yuleidy Barrientos · Matrícula 2022-0949 · ITLA — Tecnólogo en Seguridad Informática*
