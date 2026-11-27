# Proposta B-16 --- Rexistro preliminar da execución F1-01-PRE

**Estado:** proposta non aplicada\
**Data:** 25/11/2026\
**Ámbito proposto:** sección 27, Anexo B (fila 16) e dúas filas da
cabeceira\
**Restrición:** non modificar as seccións 1--26 nin executar cambios na
investigación ata autorización expresa.

------------------------------------------------------------------------

## 1. Obxectivo

Incorporar á investigación o rexistro da execución preliminar realizada
na máquina IBM i 7.4 de laboratorio sobre `SARTST/QRPGLESRC(T01)`,
distinguindo observacións transcritas, interpretacións pendentes e
evidencias orixinais non conservadas.

Esta proposta non valida o método de captura, non crea unha
`UnitVersionId` e non cambia o estado de `CAPTURE_METHOD_UNVALIDATED`.

## 2. Discrepancia nas cadeas hexadecimais

Na transcrición de `Registro_F1-01_T01_P0.md`, as cadeas `SRCDTA_HEX`
dos rexistros 3 e 4 conteñen 190 díxitos hexadecimais (95 bytes),
mentres que a saída SQL comunicada indicaba `LENGTH(HEX(SRCDTA)) = 196`
para as catro filas (98 bytes por rexistro).

Os rexistros 1 e 2 da transcrición conteñen 196 díxitos. Non se pode
determinar coa evidencia dispoñible cal dos dous datos é correcto para
os rexistros 3 e 4. A hipótese de que se perderon díxitos durante a
copia é `INF`, non un feito demostrado.

**Consecuencia:** as cadeas transcritas non se poden utilizar para
calcular `H-SOURCE-BYTES` nin para afirmar unha comparación byte a byte
completa. Cómpre recuperar unha exportación orixinal íntegra da saída
SQL e conservar a evidencia comparativa correspondente.

## 3. Clasificación proposta

Proponse clasificar esta actividade como **`F1-01-PRE`**, unha execución
preliminar fóra do protocolo formal, non avaliable mediante A1--A6b.

Motivos: 1. Non se seguiu o procedemento completo da sección 26.6. 2.
Non se conservaron todos os elementos de contexto e evidencia
requiridos, incluíndo a información de sesión, Q2, a descrición do
membro en 5250, a segunda captura e a exportación orixinal. 3. A
transcrición das cadeas `SRCDTA_HEX` presenta a discrepancia descrita na
sección 2. 4. Avaliar formalmente A1--A6b con este material mesturaría a
ausencia de evidencia preservada cunha avaliación do método de captura.

Polo tanto: - `F1-01a` continúa **sen executar formalmente**. - Non se
crea ningunha `UnitVersionId`. - `CAPTURE_METHOD_UNVALIDATED`
mantense. - `CR-20261123-001` continúa `UNLINKED`.

Non se propón clasificar esta execución como `REJECTED`: ese resultado
correspondería á avaliación formal prevista polo protocolo, non a unha
actividade preliminar incompleta que non se debe puntuar con A1--A6b.

## 4. Observacións que se propoñen rexistrar

As seguintes observacións poden incorporarse como **CE transcrita**,
explicitando que non se dispón do artefacto orixinal e limitando o seu
alcance á máquina, obxectos e sesión comunicados.

  --------------------------------------------------------------------------------
  ID                      Observación                      Clasificación e límite
  ----------------------- -------------------------------- -----------------------
  OBS-01                  A consulta a `QSYS2.SYSFILES`    `CE` transcrita;
                          devolveu os valores comunicados  limitada á saída
                          para `SARTST/QRPGLESRC`,         comunicada, sen
                          incluídos                        exportación orixinal.
                          `NATIVE_TYPE=PHYSICAL`,          
                          `FILE_TYPE=SOURCE`,              
                          `NUMBER_MEMBERS=6`,              
                          `COMMON_CCSID=284`,              
                          `RECORD_LENGTH=110`,             
                          `MAXIMUM_RECORD_LENGTH=110`,     
                          `REUSE_DELETED_RECORDS=NO` e     
                          `FILE_VRM=V7R4M0`.               

  OBS-02                  A consulta ao catálogo           `CE` transcrita sobre
                          `QSYS2.SYSCOLUMNS` confirmou a   dispoñibilidade das
                          presenza de `NUMBER_ROWS`,       columnas; non valida a
                          `NUMBER_DELETED_ROWS`,           súa semántica.
                          `LAST_CHANGE_TIMESTAMP` e        
                          `LAST_SOURCE_UPDATE_TIMESTAMP`   
                          en `QSYS2.SYSPARTITIONSTAT` no   
                          laboratorio.                     

  OBS-03                  Creouse o alias                  `CE` transcrita.
                          `SARTST.T01_ALIAS` para          
                          `SARTST.QRPGLESRC(T01)` sen que  
                          a usuaria comunicase erro.       

  OBS-04                  A consulta Q4 sobre o alias      `CE` transcrita; a
                          devolveu catro filas.            saída completa non se
                                                           conserva como
                                                           exportación orixinal.

  OBS-05                  Os fragmentos hexadecimais       `CE` transcrita de
                          visibles de `DSPPFM` comunicados concordancia parcial;
                          pola usuaria coinciden cos       non é equivalencia byte
                          fragmentos correspondentes de    a byte completa.
                          `SRCDTA_HEX` SQL.                
  --------------------------------------------------------------------------------

A clasificación `CE` transcrita non debe confundirse cunha evidencia
bruta arquivada nin estenderse a outras versións, ficheiros, CCSID,
configuracións ou membros.

## 5. Datos pendentes ou inferencias

### 5.1. Q3 / `SYSPARTITIONSTAT`

A saída transcrita contén 12 valores para 13 columnas seleccionadas. Non
se pode asignar con certeza cada valor á columna correspondente nin
afirmar que `PARTITION_TYPE` estaba baleira sen recuperar a saída
tabular orixinal.

En consecuencia: - a identificación de `NUMBER_ROWS = 4` e
`NUMBER_DELETED_ROWS = 0` queda como interpretación pendente; - a
asignación dos timestamps a `CREATE_TIMESTAMP`, `LAST_CHANGE_TIMESTAMP`
e `LAST_SOURCE_UPDATE_TIMESTAMP` queda pendente de confirmar; - non se
deben utilizar estes valores como evidencia temporal definitiva.

### 5.2. A6b / regra temporal

A6b queda `INCONCLUSIVE`.

Mesmo se a interpretación dos timestamps de Q3 fose correcta, o valor
comunicado `V = 09:34:49` estaría a 14 segundos de `T_C = 09:35:03`.
Aplicaríase CT-3 ou CT-4 da sección 26.7.5, segundo corresponda á
evidencia dispoñible sobre a base temporal. Non se debe emitir un
veredicto positivo a partir desa proximidade.

### 5.3. A3 / lonxitude

A3 non se pode comprobar coa evidencia actual. A hipótese `L = 98`
derivada de `110 − 12` depende de asumir como se almacenan ou
contabilizan os campos numéricos e de que esa resta represente a
lonxitude útil de `SRCDTA`. Esa hipótese non está demostrada pola
transcrición.

### 5.4. A5 / listing

A5 non se pode comprobar sen conservar e inspeccionar o listing en texto
requirido polo protocolo.

### 5.5. C-1 e C-4

C-1 e C-4 non se aplican a esta execución: - `T01` non contén os
caracteres discriminantes previstos para esa comprobación; - non se
observou nin se preparou un oco de RRN.

Non se debe extrapolar a coincidencia observada entre RRN e SRCSEQ neste
membro a unha regra xeral.

## 6. Nota de conciliación sobre D-F1-04

Cómpre comprobar a formulación exacta de D-F1-04 no protocolo.

Na conversa de traballo anterior, a usuaria confirmou expresamente que
estaba autorizada a utilizar `SARTST` para a PoC e a crear o alias e
`CAPTST01`. Esa confirmación debe conservarse como tal.

Porén, a autorización para utilizar a biblioteca non demostra
automaticamente que a biblioteca estea libre de uso alleo ou que se
cumpran outras condicións de illamento, se D-F1-04 as esixe
expresamente.

A proposta debe distinguir: - **autorización para realizar a PoC en
`SARTST`: confirmada pola usuaria**; - **eventual requisito de ausencia
de uso alleo/illamento da biblioteca: pendente de contrastar coa
redacción exacta de D-F1-04**.

Non se debe afirmar que D-F1-04 está completamente incumprido nin
completamente satisfeito sen resolver esa distinción.

## 7. Localización dos cambios propostos

Proponse: 1. Engadir unha **sección 27**, inmediatamente antes do Anexo
B, para documentar `F1-01-PRE`. 2. Engadir a **fila 16 do Anexo B**, co
rexistro da decisión/proposta B-16 e a súa trazabilidade. 3. Axustar
dúas filas da cabeceira que describen o número ou estado dos resultados
experimentais, porque a incorporación dunha execución preliminar fai que
a formulación actual «un único resultado experimental» deixe de
describir correctamente o contido. 4. Non modificar as seccións 1--26.
5. Non modificar outros anexos, corpus, GOLD-FULL, plans de proba nin
documentos dependentes.

A redacción exacta das dúas filas da cabeceira debe adaptarse ao texto
literal existente na investigación activa; non se debe inventar unha
substitución sen inspeccionar esa cabeceira.

## 8. Verificación obrigatoria

Se a proposta é autorizada e aplicada: - engadir marcas `[B-16]` nos
puntos modificados; - engadir a fila 16 no Anexo B; - xerar un `diff`
antes/despois; - verificar mediante comparación que as seccións 1--26
permanecen idénticas; - verificar que só se modificaron a nova sección
27, a fila 16 do Anexo B e as dúas filas da cabeceira; - informar de
calquera cambio adicional accidental e non aceptalo como parte de B-16.

## 9. Decisión pendente da usuaria

A opción recomendada é **A: manter a execución como `F1-01-PRE`**, sen
avaliala mediante A1--A6b e sen clasificala como `REJECTED`.

A opción B ---forzar unha avaliación formal co material dispoñible---
non se recomenda: produciría un resultado `REJECTED` debido á falta de
evidencia/procedemento, non necesariamente a un fallo do método de
captura.

**Estado final:** proposta pendente de revisión e autorización. Non se
aplicou ningún cambio á investigación.

------------------------------------------------------------------------

## Instrución para Claude

Trata este ficheiro como proposta B-16, non como autorización para
editar.

Antes de aplicar: 1. Comproba a investigación activa e a redacción
literal da sección 26, especialmente 26.6, 26.7.5 e D-F1-04. 2. Resolve
a nota de conciliación de D-F1-04 sen borrar a confirmación previa da
usuaria sobre a autorización para usar `SARTST`. 3. Comproba a
discrepancia de lonxitude das cadeas hexadecimais: rexistros 3 e 4
transcritos con 190 díxitos fronte aos 196 comunicados pola consulta. 4.
Propón a redacción exacta da sección 27, da fila 16 do Anexo B e das
dúas filas de cabeceira. 5. Non apliques os cambios ata recibir
autorización expresa da usuaria. 6. Se non tes acceso á investigación
activa, indícao; non simules inspección nin modificación.
