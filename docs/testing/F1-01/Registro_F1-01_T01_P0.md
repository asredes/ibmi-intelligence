# Rexistro de laboratorio: F1-01 --- captura de fontes IBM i

**Data de recompilación:** 25/11/2026\
**Ámbito:** P0 e membro `SARTST/QRPGLESRC(T01)`\
**Estado:** rexistro de traballo reconstruído a partir da conversa e das
saídas transcritas.

> **Nota de procedencia e integridade:** este documento recompila os
> datos que a usuaria pegou na conversa. Non é unha exportación orixinal
> de ACS nin unha captura de pantalla íntegra de 5250. As cadeas
> hexadecimais SQL transcríbense tal como foron achegadas; a comparación
> con `DSPPFM` baséase nos fragmentos tamén transcritos. Non se debe
> converter esta evidencia parcial nunha afirmación de validación byte a
> byte completa.

## 1. Obxectivo

Comprobar, nunha máquina IBM i 7.4 de laboratorio e sen empregar código
da aplicación real do cliente, se é posible ler un membro fonte RPG
mediante SQL e contrastar a representación hexadecimal coa visualización
de `DSPPFM`.

A finalidade é validar unha condición básica da futura ferramenta **IBM
i Application Intelligence**: obter unha captura fiel, trazable e
reproducible dos rexistros fonte.

## 2. Identificación do ámbito de proba

  Campo                        Valor observado/comunicado
  ---------------------------- -----------------------------------------
  Sistema                      Máquina IBM i de laboratorio; IBM i 7.4
  Biblioteca                   `SARTST`
  Ficheiro fonte               `QRPGLESRC`
  Membro                       `T01`
  Tipo nativo                  `PHYSICAL`
  Tipo de ficheiro             `SOURCE`
  Número de membros            `6`
  CCSID común                  `284`
  `CONTAINS_EXPLICIT_CCSID`    `NO`
  `CONTAINS_MULTIPLE_CCSIDS`   `NO`
  `REUSE_DELETED_RECORDS`      `NO`
  `MAXIMUM_RECORD_LENGTH`      `110`
  `RECORD_LENGTH`              `110`
  `FILE_VRM`                   `V7R4M0`

A máquina de laboratorio é distinta do sistema da aplicación real do
cliente. A usuaria confirmou que dispón dos permisos necesarios para
realizar as probas na biblioteca `SARTST`.

**Precaución:** os valores 110 e 284 son valores observados no catálogo.
Non se debe deducir só deles unha equivalencia entre lonxitude lóxica,
bytes físicos e caracteres. `REUSE_DELETED_RECORDS = NO` tampouco
demostra por si só unha relación universal entre RRN e orde física.

## 3. Resultados P0

### 3.1. `QSYS2.SYSCOLUMNS`

Consultouse `QSYS2.SYSCOLUMNS` para comprobar a dispoñibilidade de
columnas de `QSYS2.SYSPARTITIONSTAT`. A usuaria confirmou que están
presentes:

  Columna                          Tipo
  -------------------------------- ------------
  `NUMBER_ROWS`                    `BIGINT`
  `NUMBER_DELETED_ROWS`            `BIGINT`
  `LAST_CHANGE_TIMESTAMP`          `TIMESTMP`
  `LAST_SOURCE_UPDATE_TIMESTAMP`   `TIMESTMP`

**Conclusión acoutada:** as catro columnas están dispoñibles no catálogo
consultado desta máquina IBM i 7.4. Isto non valida por si só a
semántica temporal nin a súa idoneidade como proba de identidade ou
integridade do contido fonte.

### 3.2. `QSYS2.SYSFILES`

Consulta executada:

``` sql
SELECT
    TABLE_SCHEMA,
    TABLE_NAME,
    NATIVE_TYPE,
    FILE_TYPE,
    SQL_OBJECT_TYPE,
    NUMBER_MEMBERS,
    MAXIMUM_RECORD_LENGTH,
    RECORD_LENGTH,
    COMMON_CCSID,
    CONTAINS_EXPLICIT_CCSID,
    CONTAINS_MULTIPLE_CCSIDS,
    REUSE_DELETED_RECORDS,
    LAST_ALTERED_TIMESTAMP,
    FILE_VRM
FROM QSYS2.SYSFILES
WHERE TABLE_SCHEMA = 'SARTST'
  AND TABLE_NAME = 'QRPGLESRC';
```

Valores comunicados:

  Columna                      Valor
  ---------------------------- -----------------------
  `TABLE_SCHEMA`               `SARTST`
  `TABLE_NAME`                 `QRPGLESRC`
  `NATIVE_TYPE`                `PHYSICAL`
  `FILE_TYPE`                  `SOURCE`
  `SQL_OBJECT_TYPE`            `NULL`
  `NUMBER_MEMBERS`             `6`
  `MAXIMUM_RECORD_LENGTH`      `110`
  `RECORD_LENGTH`              `110`
  `COMMON_CCSID`               `284`
  `CONTAINS_EXPLICIT_CCSID`    `NO`
  `CONTAINS_MULTIPLE_CCSIDS`   `NO`
  `REUSE_DELETED_RECORDS`      `NO`
  `LAST_ALTERED_TIMESTAMP`     `2026-03-13 10:14:18`
  `FILE_VRM`                   `V7R4M0`

### 3.3. `QSYS2.SYSPARTITIONSTAT`

Consulta executada:

``` sql
SELECT
    TABLE_SCHEMA,
    TABLE_NAME,
    TABLE_PARTITION,
    PARTITION_TYPE,
    NUMBER_ROWS,
    NUMBER_DELETED_ROWS,
    CREATE_TIMESTAMP,
    LAST_CHANGE_TIMESTAMP,
    LAST_SOURCE_UPDATE_TIMESTAMP,
    SOURCE_TYPE,
    SYSTEM_TABLE_SCHEMA,
    SYSTEM_TABLE_NAME,
    SYSTEM_TABLE_MEMBER
FROM QSYS2.SYSPARTITIONSTAT
WHERE SYSTEM_TABLE_SCHEMA = 'SARTST'
  AND SYSTEM_TABLE_NAME = 'QRPGLESRC'
  AND SYSTEM_TABLE_MEMBER = 'T01';
```

A usuaria pegou 12 valores para 13 columnas seleccionadas:

    Posición Valor transcrito
  ---------- ------------------------------
           1 `SARTST`
           2 `QRPGLESRC`
           3 `T01`
           4 `4`
           5 `0`
           6 `2026-11-23 09:33:54.000000`
           7 `2026-11-23 09:34:49.000000`
           8 `2026-11-23 09:34:49.000000`
           9 `RPGLE`
          10 `SARTST`
          11 `QRPGLESRC`
          12 `T01`

A saída pegada na conversa contén 12 valores para 13 columnas. Polo
tanto, `PARTITION_TYPE` aparece omitido ou baleiro na transcrición. Non
se lle asigna ningún valor sen recuperar a saída tabular orixinal.

A interpretación provisional é que se observaron 4 filas e 0 filas
eliminadas. Os timestamps comunicados son `09:33:54` para
`CREATE_TIMESTAMP` e `09:34:49` para `LAST_CHANGE_TIMESTAMP` e
`LAST_SOURCE_UPDATE_TIMESTAMP`. Son observacións de catálogo, non unha
proba de identidade dos bytes.

## 4. Fonte T01 e compilación

Fonte de proba coñecida:

``` rpgle
**FREE
dcl-s n int(10);
n = 1;
return;
```

Datos de compilación comunicados:

  Campo               Valor
  ------------------- ----------------------
  `CompileRunId`      `CR-20261123-001`
  Resultado           Compilación correcta
  Severidade máxima   `00`
  Compilador          `5770WDS V7R4M0`

O `CompileRunId` quedou inicialmente **`UNLINKED`** porque non se
capturaran os bytes exactos da fonte antes da compilación. A proba
actual de lectura non modifica ese feito nin permite reconstruír
retroactivamente a identidade exacta da fonte compilada.

## 5. Alias SQL e extracción do membro

Alias utilizado:

``` sql
CREATE ALIAS SARTST.T01_ALIAS
FOR SARTST.QRPGLESRC(T01);
```

Consulta de extracción:

``` sql
SELECT
    RRN(A) AS RRN,
    SRCSEQ,
    SRCDAT,
    HEX(SRCDTA) AS SRCDTA_HEX,
    LENGTH(HEX(SRCDTA)) AS SRCDTA_HEX_LEN,
    HEX(SRCSEQ) AS SRCSEQ_HEX,
    HEX(SRCDAT) AS SRCDAT_HEX
FROM SARTST.T01_ALIAS A
ORDER BY RRN(A);
```

A consulta devolveu catro filas. En cada fila, `RRN` e `SRCSEQ` foron 1,
2, 3 e 4 respectivamente; `SRCDAT` foi `261123` nas catro filas.
`LENGTH(HEX(SRCDTA))` devolveu `196` en todas as filas, é dicir, 196
díxitos hexadecimais que representan 98 bytes por rexistro.

### 5.1. Saída SQL transcrita na conversa

Os seguintes valores son as cadeas `SRCDTA_HEX` pegadas pola usuaria.
Mantéñense como transcrición da conversa; para unha auditoría formal
convén gardar tamén unha exportación directa da grella de ACS.

**Rexistro 1 --- RRN 1, SRCSEQ 1, SRCDAT 261123**

``` text
5C5CC6D9C5C54040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040
```

**Rexistro 2 --- RRN 2, SRCSEQ 2, SRCDAT 261123**

``` text
84839360A24095408995A34DF1F05D5E40404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040
```

**Rexistro 3 --- RRN 3, SRCSEQ 3, SRCDAT 261123**

``` text
95407E40F15E4040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040
```

**Rexistro 4 --- RRN 4, SRCSEQ 4, SRCDAT 261123**

``` text
9985A3A499955E40404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040404040
```

## 6. Contraste coa visualización `DSPPFM`

Comando executado:

``` cl
DSPPFM FILE(SARTST/QRPGLESRC) MBR(T01)
```

A usuaria comunicou a visualización hexadecimal das primeiras partes dos
catro rexistros. Indicou despois que había máis información accesible
premendo **F20**, e transcribiu os fragmentos adicionais:

-   Rexistro 1: `40404040` repetido ata o final da parte mostrada.
-   Rexistro 2: `8995A34D F1F05D5E`, seguido de bytes `40404040`
    (espazos).
-   Rexistro 3: `40404040` repetido.
-   Rexistro 4: `40404040` repetido.

Os prefixos hexadecimais comunicados desde `DSPPFM` coinciden cos
prefixos de `SRCDTA_HEX` de SQL. O fragmento adicional do rexistro 2 é
coherente coa continuación do texto `int(10);`. A representación `40` é
coherente con espazos en EBCDIC.

### 6.1. Límite da evidencia

Os fragmentos de `DSPPFM` foron transcritos manualmente e non se
conservaron as catro secuencias completas de 98 bytes en formato
continuo. Os grupos de `40404040` foron descritos como repetidos, non
copiados como unha secuencia íntegra con reconto verificable.

Polo tanto, a conversa permite afirmar **concordancia dos fragmentos
visibles e coherencia dos espazos finais**, pero non unha comparación
byte a byte completa dos catro rexistros.

## 7. Avaliación provisional

  -----------------------------------------------------------------------
  Aspecto                 Resultado               Alcance / límite
  ----------------------- ----------------------- -----------------------
  Alias e consulta SQL    Executados; 4 filas     Membro T01 e ruta SQL
                          devoltas                observados

  RRN / SRCSEQ            Valores 1--4            Só neste membro e
                          coincidentes            captura

  SRCDAT                  `261123` nas catro      Dato observado
                          filas                   

  Lonxitude `HEX(SRCDTA)` 196 caracteres / 98     Valor comunicado pola
                          bytes                   consulta

  Prefixos SQL vs. DSPPFM Concordancia observada  Comparación dos
                                                  fragmentos transcritos

  Bytes finais / espazos  Coherentes              Non hai comparación
                                                  integral conservada

  Validación byte a byte  **PENDENTE**            Falta evidencia DSPPFM
  completa                                        completa e exportación
                                                  SQL preservada

  Validez xeral do método **NON DEMOSTRADA**      Un único membro,
                                                  ficheiro, sistema e
                                                  ruta
  -----------------------------------------------------------------------

**Clasificación recomendada:** resultado positivo preliminar da lectura
SQL e da concordancia parcial con `DSPPFM`; non etiquetar aínda como
`CE` de equivalencia byte a byte completa. A observación queda limitada
ao sistema IBM i 7.4 de laboratorio, ficheiro `SARTST/QRPGLESRC`, membro
`T01`, CCSID común 284 e configuración observada.

## 8. Pendentes antes de continuar

1.  Recuperar e gardar a saída SQL completa directamente desde ACS,
    incluídas as catro cadeas `SRCDTA_HEX`.
2.  Se se pretende pechar a comparación integral, obter unha
    representación `DSPPFM` que permita reconstruír e verificar os 98
    bytes de cada rexistro, non só fragmentos.
3.  Conservar a saída tabular orixinal de `SYSPARTITIONSTAT` para
    aclarar o valor ou campo baleiro de `PARTITION_TYPE`.
4.  Manter o resultado como parcial ata completar a evidencia anterior.
5.  Só despois iniciar `CAPTST01`, o membro controlado para probar
    espazos finais, rexistros baleiros e outras condicións de captura.

## 9. Precaucións de integridade

-   Non modificar nin recompilar `T01` durante esta fase de captura.
-   Non eliminar nin recrear o alias sen rexistrar previamente o estado
    e o motivo.
-   Non empregar fontes da aplicación real do cliente nas probas de
    laboratorio.
-   Non interpretar a coincidencia `RRN = SRCSEQ` neste exemplo como
    unha regra universal.
-   Non deducir integridade dos bytes a partir de timestamps ou
    metadatos de catálogo.
-   Non declarar validación xeral do método a partir dun único membro.

------------------------------------------------------------------------

# Instrucións para Claude

Quero que incorpores este rexistro á investigación activa do proxecto
IBM i Application Intelligence, respectando a estrutura, nomenclatura e
protocolo de evidencias xa establecidos na investigación (etiquetas
`CD`, `CD-R`, `CD-F`, `CE`, `INF`, `PV`, `Proposta`, ou as equivalentes
que xa use o documento).

**Non inventes datos nin completes lagoas por inferencia.** Trata este
documento como unha transcrición recompilada da sesión, non como unha
exportación bruta dos sistemas.

Antes de editar:

1.  Localiza a sección exacta da investigación onde corresponde
    rexistrar o avance de F1-01/P0/T01.
2.  Comproba a versión e o estado actual do documento e evita duplicar
    contido xa incorporado.
3.  Identifica que afirmacións poden incorporarse como observacións
    experimentais limitadas e cales deben permanecer como pendentes.
4.  Mantén explícito que a comparación SQL--`DSPPFM` é parcial: os
    prefixos coinciden e os espazos finais son coherentes, pero non se
    conservou unha comparación integral dos 98 bytes de cada rexistro.
5.  Non marques como `CE` unha equivalencia byte a byte completa nin a
    validez xeral da ruta de captura.
6.  Non inicies aínda `CAPTST01`, non cambies o protocolo de probas e
    non modifiques o código fonte `T01`.
7.  Non alteres outras seccións, anexos, corpus, GOLD-FULL ou plans de
    proba que non sexan necesarios para rexistrar este resultado.

**Entrega solicitada:** propón primeiro os cambios concretos, indicando
seccións e texto a engadir/modificar. Non apliques cambios ata que eu os
revise e autorice. Se a investigación activa non está dispoñible,
indícao e non simules a súa actualización.
