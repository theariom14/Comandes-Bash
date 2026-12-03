### Exercici 1:

# a)
La diferencia entre emular i virtualitzar un sistema es:
  Virtualitzar: Es una capa de programari anomenada hipervisor reparteix els recursos físics de l'ordinador directament entre el sistema amfitrió i el convidat. El procesador executa ordres de forma nativa, sense que faci falta traduirlo.

  Emular: Simula una maquina real pero sense que tigui cap component fisic real.

  Emular consoles: Utilitzen xips molt més personalitzats que l'ordinador no ente de forma nativa. I per a poder executar-ho ho ha de fer amb unes instruccions molt especifiques pas a pas.

# b)
Comandes de bash: 
- pwd: Print Working Directory.

- ls: List.
<img width="1033" height="65" alt="image" src="https://github.com/user-attachments/assets/8addf3e6-4cae-4fd9-a9ea-99975d95d079" />

- cd: Change Directory.
<img width="340" height="42" alt="image" src="https://github.com/user-attachments/assets/d9a07b4e-4945-449e-b0f9-f635e32423a5" />

- mkdir: Make Directory.
<img width="346" height="48" alt="image" src="https://github.com/user-attachments/assets/473737bb-e691-4ce5-87af-16272fecee33" />

- touch: crear un fitxer nou.

- cp: Copy.

- mv: Move o també per a cambiar el nom del ficher/direcotri.

- rm: Remove.
<img width="320" height="35" alt="image" src="https://github.com/user-attachments/assets/7408ae38-da17-4786-81d1-45604b80f7ad" />

- cat: mostar el contingut d'un fitxer.

- head / tail: mirar les 10 primeres línies i les 10 últimes d'un fitxer.

- vi: obres el editor de text avançat.

- nano: el editor de text bàsic.

- help: obres l'ajuda bàsica de les comandes.

- apt update: actualitzes la llista de programes i paquets que hi han als repositoris.

- apt upgrade: actualitzes els programes que tens instal·lats a la teva maquina.

- man: obres el manual.

# c)
Compilat: (arxiu .cpp)
Transforma tot el codi font directament en un fitxer binari per a que l'ordinador ho entengui, ho fa avans de fer cap altre execució, això fa que el programa funcioni d'una forma més eficient.

  Fase 1: Es redacta el codi font i es desa amb l'extensió .cpp.

  Fase 2: Es fa servir un compilador per traduir tot el conjunt d'instruccions en un executable.

  Fase 3: Es llença i s'executa el fitxer final directament a la màquina.

  
Interpretat: (arxiu .sh)
S'utilitza l'intèrpret (un component extern) que llegeix, tradueix i executa el codi, tot a la vegada, mentre el sistema executa les seves accións.

### Exercici 2:

# a)
• Crea un directori anomenat docs_bash dins de la teva carpeta personal.

<img width="373" height="49" alt="Screenshot 2026-11-05 125613" src="https://github.com/user-attachments/assets/00896c11-92e5-4382-9057-c1263a97a3bb" />

• Dins de docs_bash, crea els dos subdirectoris scripts i info.

<img width="432" height="54" alt="image" src="https://github.com/user-attachments/assets/4a9d2774-2ef5-431d-bb95-2a0cd821e0a5" />

• A la mateixa carpeta, utilitza touch per crear un fitxer buit anomenat README.md.

<img width="424" height="28" alt="image" src="https://github.com/user-attachments/assets/e4cfd5bd-807c-4e78-acfa-db4712a72322" />

• Combina l'instrucció echo, whoami i date per mostrar per pantalla la informació de l'usuari i data actuals.

<img width="693" height="52" alt="image" src="https://github.com/user-attachments/assets/42f353b3-e378-442c-a436-120b242a4286" />

Utilitza $ echo "..." >> usuaris.log per crear un fitxer usuaris.log que registri l'informació de l'usuari i data actuals (punt anterior).

<img width="780" height="64" alt="Screenshot 2026-11-05 132357" src="https://github.com/user-attachments/assets/b5208a22-f8b4-41b6-8cf3-8187ade39ae3" />


# b)
• Crea el script sys_check.sh a la carpeta scripts i mostra l'escructura del projecte amb $ ls * des del directory docs_bash.

• Utilitza nano o vim per editar el fitxer, aquest ha d'imprimir la data actual i actualitzar la llibreria de paquets del sistema.

• Executa el fitxer resultant amb $ bash sys_check.sh i documenta per què surt un error i com solucionar-ho.

ACABAR B Y HACER C y D


