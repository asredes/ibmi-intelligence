# Fases A e B — Análise e arquitectura (revisión crítica)

| Campo | Valor |
|---|---|
| Versión | **0.2** (substitúe a `claude/ARCHITECTURE_PHASE_A_B.md` v0.1, que se conserva sen cambios como versión descartada) |
| Data | 2026-11-27 |
| Estado | **Proposta en revisión.** Non hai código nin implementación. Ningunha decisión deste documento está pechada sen aprobación da usuaria |
| Base | Observacións da usuaria do 27-11-2026; `PROJECT_SPECIFICATION.md`; `RESEARCH_BASELINE.md`; `DECISIONS_AND_OPEN_QUESTIONS.md`; `VALIDATION_AND_TEST_PLAN.md`; **`GOLD-FULL_v0.1.3.md`**; **`Investigacion_6.8.1_rev_T01_Fase1.md`** (ata B-15); `Registro_F1-01_T01_P0.md`; `Proposta_B-16_F1-01_preliminar_rev1.md` (aínda non aplicada) |
| Non modifica | GOLD-FULL v0.1.3, Investigación 6.8.1, protocolo F1-01, corpus, `CAPTST01` (non iniciado), T01 |

---

## 0. Revisión crítica da v0.1 e convención de etiquetas

### 0.1 Erros da v0.1

| # | Erro da v0.1 | Consecuencia | Corrección na v0.2 |
|---|---|---|---|
| E-1 | **Ignorou o modelo xa existente no Project** (GOLD-FULL v0.1.3, Investigación 6.8.1). Propuxo entidades novas (`source_member`, `content_hash`, `ExtractionRun`…) sen relacionalas con `UnitId`, `UnitVersionId`, `SourceCapture`, `CompileRun`, `compiled_version_link` nin `SOURCE_VALIDITY` | Dúas nomenclaturas paralelas, e risco de contradicións silenciosas | §B5 reutiliza a nomenclatura existente e só engade o que falta (sistema, obxecto, inventario, cobertura, referencias de catálogo) |
| E-2 | Escribiu "H-01: `miibmi` apunta ao laboratorio" como hipótese principal | Era falsa: **`miibmi` conecta con IDOCTOR** | §A1 e §B2 |
| E-3 | Recomendou JTOpen como transporte principal sen proba comparativa e sen ter en conta a evidencia de SSH | Decisión prematura | §B3: proba comparativa PoC-T con criterios explícitos |
| E-4 | Tratou "só lectura" como un problema de QTEMP e de `DSPPGMREF`. Non tivo en conta que **o método de captura xa probado no laboratorio (R-SQL-HEX) crea un alias persistente** na biblioteca analizada | O método actual non se pode usar en IDOCTOR tal como está | §B6: inventario operación por operación |
| E-5 | Non identificou efectos secundarios fóra de QTEMP (paquetes SQL, spool, ficheiros no IFS, historial do shell, bloqueos) | Unha definición de "só lectura" incompleta | §B6.2 |
| E-6 | O inventario estaba descrito por táboas, non por **feito extraíble**, e non distinguía catálogo, outras operacións e o non validado | Non se podía usar como alcance | §B4 |
| E-7 | Etiquetas propias ([Doc], [Probado]…) distintas das do Project (CD, CD-R, CE, INF, PV) | Confusión de niveis de evidencia | §0.2 |
| E-8 | Para `PROGRAM_INFO` non indicou que as columnas de fonte só aplican a OPM | Inventario de compilación incorrecto para ILE | §B4.6 |

### 0.2 Etiquetas deste documento e correspondencia co Project

| Etiqueta pedida | Significado neste documento | Equivalente no Project |
|---|---|---|
| **Confirmado (Doc)** | Documentación IBM ou repositorio oficial consultados por min, con ligazón | CD |
| **Confirmado (Usuaria)** | Declaración expresa da usuaria, sen evidencia primaria conservada no Project | Declaración (como en Inv. 6.8.1 §21.1) |
| **Probado** | Observado nunha execución real. Indícase se a evidencia é **primaria conservada** ou **transcrita** | CE / CE (transcrita) |
| **Inferido** | Dedución técnica razoable sen fonte directa | INF |
| **Hipótese** | Suposición que se formula para probala | — (PV con proba proposta) |
| **Proposta** | Decisión de deseño que propoño | Proposta |
| **Pendente de validación** | Falta documentación ou proba | PV / CD-R pendente de cotexo |

Nota: os resultados sobre `SARTST/QRPGLESRC(T01)` do 25-11-2026 son **Probado (transcrito)**, non evidencia primaria (Proposta B-16, 27.1). Non os elevo.

---

# FASE A — Análise

## A1. Feitos de partida

### A1.1 Máquinas

| ID | Feito | Etiqueta |
|---|---|---|
| F-01 | **IBMIFP** é a máquina de laboratorio, IBM i 7.4 | Confirmado (Usuaria) |
| F-02 | **IDOCTOR** é a máquina que contén as bibliotecas SI5, SI5APP, SI5DTA, SI5V30 e SI5WRK, IBM i 7.5 | Confirmado (Usuaria) |
| F-03 | O alias SSH `miibmi` conecta actualmente con **IDOCTOR** | Confirmado (Usuaria) |
| F-04 | A conexión SSH con IDOCTOR funciona e permite operacións de lectura | Confirmado (Usuaria). Que operacións concretas se executaron e con que resultado: **Pendente** (non hai rexistro no Project) |
| F-05 | Hai acceso SSH a IBMIFP | **Pendente de validación**: non consta |
| F-06 | ACS Run SQL Scripts funciona contra o laboratorio (execucións do 23 e do 25-11-2026) | Probado (transcrito) |
| F-07 | ACS Run SQL Scripts usa o controlador JDBC do Toolbox | Inferido (Inv. 6.8.1 §26.2) |
| F-08 | Por tanto, **desde o PC chégase ao servidor de base de datos do laboratorio por unha canle tipo JDBC** | Inferido de F-06 + F-07. Que portos e que configuración: Pendente |
| F-09 | Desde o PC chégase ao servidor de base de datos de IDOCTOR | **Pendente de validación** |
| F-10 | IDOCTOR e a aplicación BRUGAROLAS son a mesma aplicación | **Non confirmado.** Non se asume |
| F-11 | Nome de sistema que devolve cada máquina (o que verá a garda de identidade) | **Pendente**: non rexistrado. Inv. 6.8.1 §27.1 xa sinala que non se rexistrou o nome do sistema do laboratorio |

### A1.2 H-01 e P-00 actualizados

**H-01 (substitúe á da v0.1):** *Ningún alias, perfil ou configuración por defecto do ambiente de desenvolvemento debe apuntar a IDOCTOR.*
- Estado actual: **vulnerado**. `miibmi` é un alias xenérico e apunta á máquina real.
- Risco: unha orde escrita para o laboratorio (`ssh miibmi …`) executaríase en IDOCTOR.
- **Proposta:** substituír o alias por dous con nomes inequívocos, por exemplo `ibmifp-lab` e `idoctor-ro`, e retirar `miibmi` ou deixalo sen uso. A ferramenta nunca acepta un alias como identidade: comproba o sistema despois de conectar (§B2).
- Etiqueta: Proposta. É un cambio na configuración do PC, non no IBM i.

**P-00 (substitúe á da v0.1):** *Obter e rexistrar a identidade observable de cada máquina, só con lectura.*

| Paso | Máquina | Contido | Etiqueta |
|---|---|---|---|
| P-00a | IDOCTOR por SSH (alias actual) | Executar unha orde non interactiva que devolva o nome do sistema (método candidato: `uname -n` en PASE ou unha consulta SQL de identidade, §B5.1). Conservar a saída literal | Pendente. Método exacto: Pendente |
| P-00b | IBMIFP por ACS | Unha consulta SQL de identidade do sistema. Conservar a exportación | Pendente |
| P-00c | IBMIFP por SSH | Comprobar se hai servidor SSH. Se o hai, repetir P-00a | Pendente (F-05) |
| P-00d | Ambas | Comprobar que os identificadores son distintos e rexistralos como `expected_identity` dos perfís | Pendente |

Criterio de aceptación: dous identificadores distintos, obtidos por cada canle dispoñible e coincidentes entre canles da mesma máquina. Se non coinciden, **deter** e investigar antes de calquera outra proba.

## A2. Contradicións e tensións

| ID | Contradición | Estado | Tratamento |
|---|---|---|---|
| C-01 | O Project fala de BRUGAROLAS; a especificación nova, de IDOCTOR/SI5\* | **Aberta** | Tratar IDOCTOR como perfil propio. `PROJECT_SPECIFICATION.md` debe engadir IDOCTOR sen identificalo con BRUGAROLAS |
| C-02 | SSH dá un shell; a especificación pide unha lista controlada de operacións | Mantense | A allowlist só controla o noso cliente. O límite real é a autoridade do perfil SARARB (§B6.4) |
| C-03 | "Só lectura" vs operacións que crean obxectos | **Reformulada** | §B6: catro clases de efecto e dous modos |
| C-04 | "Inventario completo" vs autorización | Mantense | Cobertura como entidade de primeira clase (§B5.7) |
| C-05 | "Regras de negocio" vs determinismo | Mantense | Só regras candidatas, fóra do MVP |
| C-06 | Alcance do MVP pegado vs `PROJECT_SPECIFICATION.md` | Mantense | Detección de capacidades dentro; CL fóra da primeira vertical |
| C-07 | Java vs Node | Mantense, desacoplada do transporte | §B8 |
| **C-09** | O único alias SSH probado apunta a IDOCTOR, pero o desenvolvemento debe facerse no laboratorio | **Nova** | H-01, P-00 e perfís separados (§B2) |
| **C-10** | O método de captura do laboratorio (R-SQL-HEX) crea un alias SQL **persistente** na biblioteca analizada; en IDOCTOR iso está prohibido | **Nova** | Na ferramenta, R-SQL-HEX só é válido en modo LAB. En IDOCTOR necesítase un método que non cree obxectos e que demostre a mesma fidelidade (§B3) |
| **C-11** | Modelo da v0.1 vs GOLD-FULL/6.8.1 | **Nova, resolta** | §B5 adopta a nomenclatura existente |

## A3. Riscos

Complementan R1–R9 de `DECISIONS_AND_OPEN_QUESTIONS.md`.

| ID | Risco | Mitigación |
|---|---|---|
| R10 | Execución na máquina equivocada (C-09) | Garda de identidade obrigatoria; perfís sen valor por defecto; o perfil IDOCTOR en modo `STRICT_READ_ONLY` (§B2) |
| R11 | O transporte escollido no laboratorio non está dispoñible en IDOCTOR (portos, servizos) | PoC-T mide tamén os prerrequisitos. A arquitectura admite un provedor por capacidade (§B3.5) |
| R12 | Saídas de texto de Qshell ou PASE sen formato contractual | Medido en PoC-T (criterio K-5) |
| R13 | Reproducibilidade imposible se a análise le do IBM i | Snapshot inmutable (§B1) |
| R14 | Diferenzas 7.4/7.5 en servizos e columnas | Perfil de capacidades por execución; P0 (como en Inv. 6.8.1 §26.3) antes de cada catálogo |
| R15 | Asumir que o laboratorio representa IDOCTOR | Validación final en IDOCTOR só con operacións autorizadas de modo estrito |
| R16 | Fontes do cliente fóra do seu ámbito | Snapshots de IDOCTOR fóra de Git e do Project |
| **R17** | Un método válido no laboratorio non o é en IDOCTOR porque crea obxectos (C-10) | Requisito de *pegada cero* medido en PoC-T (K-1) |
| **R18** | Efectos secundarios non obvios: paquetes SQL, spool, historial do shell, entradas de auditoría, bloqueos sobre membros en uso | §B6.2 e proba de pegada (§B6.5) |
| **R19** | A lectura dun membro abre o ficheiro e pode competir cun traballo de produción que necesite acceso exclusivo | Hipótese de baixo impacto. Pendente: rexistrar bloqueos e mensaxes; xanelas de extracción acordadas para IDOCTOR |

## A4. Decisións técnicas

| ID | Decisión | Estado na v0.2 |
|---|---|---|
| D-01 | Linguaxe do backend | Proposta: Java 21. Independente de D-02 (§B8) |
| **D-02** | Transporte cara a IBM i | **Non se pecha.** Substitúese por PoC-T (§B3). Pódese escoller un transporte distinto por capacidade |
| D-03 | Definición de "só lectura" | **Proposta reformulada:** dous modos, LAB e STRICT_READ_ONLY. En STRICT, nin sequera QTEMP (§B6.3) |
| **D-04** | Método de lectura de membros | **Non se pecha.** Candidatos M1–M5 en PoC-T. R-SQL-HEX segue sendo o método de referencia do laboratorio segundo F1-01 |
| D-05 | Parser RPG | Sen cambios: depende da PoC de parsers de Inv. 6.8.1 |
| D-06 | Persistencia | Proposta: SQLite |
| D-07/D-08 | Frontend e grafos | Proposta: React + TS + Vite; Cytoscape.js |
| D-09 | Credenciais | Proposta: pedilas en cada sesión e gardalas só en memoria; chave SSH distinta por máquina |
| **D-10** | Identidade de sistema | Proposta: `SystemId` lóxico asignado por nós + identidade observada verificada (§B5.1) |
| **D-11** | Encarnación de obxectos | Proposta: distinguir un obxecto borrado e recreado co mesmo nome (§B5.2) |

---

# FASE B — Arquitectura

## B1. Principio estrutural (mantense da v0.1)

Hai dous momentos separados:
- **En liña:** só no módulo de extracción, só operacións permitidas polo modo do perfil, e o resultado é sempre un **snapshot inmutable**.
- **Fóra de liña:** normalización, parsing, resolución e grafo. Traballan sobre o snapshot e **nunca** se conectan ao IBM i.

Isto concorda co principio de Inv. 6.8.1 de conservar as saídas nativas íntegras e normalizar despois cunha regra versionada (§7.2.1). Etiqueta: Proposta.

## B2. Perfís de conexión e separación de máquinas

### B2.1 Contido dun perfil (Proposta)

| Campo | Laboratorio | IDOCTOR |
|---|---|---|
| `profile_id` | `LAB-IBMIFP` | `TGT-IDOCTOR` |
| `system_id` (lóxico) | `IBMIFP` | `IDOCTOR` |
| `expected_identity` | Resultado de P-00b/c | Resultado de P-00a |
| `expected_release` | 7.4 | 7.5 |
| `mode` | `LAB` | `STRICT_READ_ONLY` |
| `transports` | Os que gañen PoC-T | Só os que pasen K-1 en modo estrito |
| `ssh_host_alias` | `ibmifp-lab` (se existe SSH) | `idoctor-ro` |
| `allowed_libraries` | `SARTST` e as bibliotecas de laboratorio autorizadas | SI5, SI5APP, SI5DTA, SI5V30, SI5WRK |
| `snapshot_root` | Cartafol de laboratorio | **Cartafol separado**, excluído de Git |
| Credenciais | Non se gardan no perfil | Non se gardan no perfil; chave SSH propia |

### B2.2 Regras (Proposta)

1. Non hai perfil por defecto. Cada orde indica o perfil.
2. Despois de conectar, e antes de calquera operación, compróbase a identidade observada contra `expected_identity`. Se non coincide, a sesión péchase e o intento rexístrase.
3. Un snapshot leva o `profile_id` e a identidade observada. Non se poden mesturar snapshots de perfís distintos nunha mesma `AnalysisRun`.
4. O modo vai no perfil, non nun parámetro da orde. Para pasar IDOCTOR a LAB hai que editar o perfil, non abonda cunha opción.
5. A biblioteca permitida compróbase antes de enviar a operación.

## B3. Conectividade: proba comparativa PoC-T (laboratorio)

**Obxectivo:** escoller, con evidencia, o transporte para cada **capacidade** (metadatos de catálogo, lectura de membros e, en modo LAB, referencias compiladas), e saber cales se poden usar en modo estrito. **Só en IBMIFP.**

### B3.1 Candidatos de transporte

| ID | Transporte | Que se executa | Prerrequisitos | Etiqueta |
|---|---|---|---|---|
| T-1 | SSH + Qshell `db2` | SQL de catálogo como orde non interactiva | Servidor SSH en IBMIFP (F-05) | A utilidade `db2` executa sentenzas SQL mediante CLI: Confirmado (Doc 7.1). Vixencia en 7.4 e formato da saída: Pendente |
| T-2 | JDBC JTOpen | SQL de catálogo | Portos do host server accesibles (F-08) | Os portos están documentados: Confirmado (Doc). Que funcione desde o noso proceso: Pendente |
| T-ref | ACS Run SQL Scripts | Mesmas consultas, manualmente | Xa funciona (F-06) | **Referencia de comparación, non candidato** |

### B3.2 Métodos de lectura de membros

| ID | Método | Crea obxectos? | Etiqueta |
|---|---|---|---|
| M-1 | **R-SQL-HEX** con alias persistente na biblioteca (método F1-01) | **Si**: alias en `SARTST` | Probado (transcrito) en T01 do laboratorio; validación do método pendente (F1-01b) |
| M-1q | R-SQL-HEX con alias en **QTEMP** | Si, temporal do traballo | Hipótese: require que a creación e a consulta vaian na mesma sesión de servidor |
| M-2 | `Rfile -r` por SSH; variante con `-s` para conservar secuencia e data | Non (Inferido) | Sen `-s`, Rfile elimina os 12 primeiros bytes de cada rexistro (secuencia e data): Confirmado (Doc 7.4). Conversión de CCSID da saída: Pendente |
| M-3 | `QSYS2.IFS_READ_BINARY` sobre `/QSYS.LIB/LIB.LIB/FICH.FILE/MBR.MBR` | Non (Inferido) | A función documenta requisitos de autoridade específicos para obxectos do sistema de ficheiros QSYS.LIB: Confirmado (Doc 7.4). Que devolva os bytes de `SRCDTA` e onde corta as liñas: **Pendente** |
| M-4 | JTOpen, acceso por rexistro (record-level) ao membro | Non (Inferido) | Pendente: clases, servidor e portos sen verificar nesta sesión |
| M-5 | JTOpen, lectura IFS do membro como fluxo | Non (Inferido) | Pendente |
| M-ref | `DSPPFM` en hexadecimal (5250) | Non | Interface de referencia de F1-01b (Inv. 6.8.1 §26.4) |
| — | `CPYTOSTMF` ou calquera copia a IFS | Si (ficheiro no IFS) | **Descartado** en ambos os modos |

### B3.3 Que se mide

| ID | Criterio | Como se mide | Tipo |
|---|---|---|---|
| K-1 | **Pegada:** obxectos, ficheiros, spool, paquetes SQL ou historial creados no IBM i | Proba de pegada antes/despois (§B6.5) | **Porta obrigatoria** para modo estrito |
| K-2 | **Fidelidade de bytes** de `SRCDTA` | Comparación co membro de validación e `DSPPFM`, coa mesma regra de bytes coñecidos KB-1..KB-5 de Inv. 6.8.1 §26.4.3 | **Porta obrigatoria** para lectura de membros |
| K-3 | Conservación de `SRCSEQ` e `SRCDAT` | Presenza e valor por rexistro, comparados con M-1/M-ref | Obrigatorio para H-RECORD-IMAGE; desexable no resto |
| K-4 | **Determinismo:** dúas lecturas seguidas dan o mesmo H-SOURCE-BYTES | Regra de hash de Inv. 6.8.1 §26.5.1 | Porta obrigatoria |
| K-5 | **Estrutura da saída:** tipada (columnas, tipos, NULL) ou texto que hai que analizar | Comprobar NULL, valores con espazos finais, separadores dentro dos datos e truncamentos | Ponderado |
| K-6 | **Observabilidade de erros e avisos** (SQLSTATE 01548, mensaxes CPF, código de saída) | Provocar unha autorización parcial cun perfil restrinxido e unha biblioteca inexistente | Porta obrigatoria: un aviso que non se poida observar fai imposible declarar a cobertura |
| K-7 | **Control do CCSID** da sesión ou do traballo, e posibilidade de rexistralo | Obter o CCSID efectivo por cada canle | Obrigatorio |
| K-8 | Prerrequisitos no IBM i (portos, servizos, instalacións) e se existen en IDOCTOR | Lista; para IDOCTOR só confirmación da usuaria ou do responsable | Ponderado; un prerrequisito non dispoñible en IDOCTOR descarta a opción para ese perfil |
| K-9 | Rendemento (tempo por consulta de inventario; tempo e bytes por membro; por 100 membros) | Medición repetida, mediana e máximo | Ponderado (non decide por si só) |
| K-10 | Seguridade da canle (cifrado, credenciais, posibilidade de restrinxir ordes) | Revisión | Ponderado |
| K-11 | Complexidade de implementación e dependencias no PC | Revisión | Ponderado |

### B3.4 Regra de decisión (Proposta)

1. Para cada **capacidade**, descártase todo método que non pase as portas obrigatorias aplicables (K-2, K-4 e K-6; K-1 se se quere usar en modo estrito).
2. Entre os que pasan, prefírese o de **saída tipada** (K-5) e **menos prerrequisitos en IDOCTOR** (K-8). Rendemento e complexidade só desempatan.
3. Se ningún método de lectura de membros pasa K-1 e K-2 á vez, a capacidade "lectura de fontes en modo estrito" queda `UNAVAILABLE_BY_POLICY` ata unha nova decisión. **Non se relaxa o modo para cubrir a lagoa.**
4. Pódense escoller transportes distintos por capacidade (por exemplo, catálogos por un e membros por outro). Iso non complica a arquitectura, porque cada capacidade ten o seu provedor detrás dun contrato (§B3.5).

### B3.5 Implicación arquitectónica

Hai un contrato por **capacidade**, non por transporte:
- `CatalogQueryProvider`
- `MemberReadProvider`
- `CompiledReferenceProvider` (só en modo LAB, §B6)

Cada provedor declara o seu modo permitido e a súa pegada medida (K-1). O perfil escolle un provedor por capacidade. Etiqueta: Proposta.

### B3.6 Relación co protocolo F1-01

- PoC-T **non substitúe** F1-01 nin as súas decisións pendentes (B-16, `T01_ALIAS`).
- O membro de validación con bytes coñecidos é o mesmo concepto que `CAPTST01` (F1-01b), que **non está iniciado**. **Decisión pendente da usuaria:** reutilizar `CAPTST01` cando exista, ou crear un membro propio de PoC-T. Non o decido aquí.
- PoC-T executaríase despois do paso 0 de F1-01 (illamento de `SARTST`), porque crea obxectos no laboratorio.

## B4. Alcance exacto do primeiro inventario determinista

Columna **Fonte**: **CAT** = catálogo ou servizo SQL; **OP** = outra operación (comando, API ou lectura); **NV** = sen validar.

### B4.1 Bibliotecas

| Feito | Fonte | Detalle | Etiqueta |
|---|---|---|---|
| Lista de bibliotecas do sistema | CAT | `OBJECT_STATISTICS('*ALLSIMPLE', '*LIB')` | Confirmado (Doc: IBM Support recomenda esta consulta para obter a lista de bibliotecas) |
| Atributos das bibliotecas do ámbito (texto, tipo, ASP, datas) | CAT | `OBJECT_STATISTICS('QSYS', '*LIB')` filtrado polas bibliotecas do perfil, ou un servizo específico de bibliotecas | Columnas exactas: Pendente (P0) |
| Bibliotecas en IASP | — | Fóra do primeiro inventario | Proposta: rexistrar como `UNSUPPORTED` se aparece |

### B4.2 Obxectos

| Feito | Fonte | Detalle | Etiqueta |
|---|---|---|---|
| Nome, tipo, atributo, texto, propietario, datas de creación e cambio | CAT | `OBJECT_STATISTICS(lib, '*ALL')` | Táboa de función documentada: Confirmado (Doc). Columnas en 7.4 e 7.5: Pendente (P0) |
| Detalle completo vs parcial | CAT | Con \*EXECUTE sobre a biblioteca e \*OBJOPR + \*READ sobre o obxecto devólvese detalle completo; se non, información parcial co aviso SQL 01548 | Confirmado (Doc 7.2). Vixencia en 7.4/7.5: Inferido |
| Fonte declarado do obxecto (`SOURCE_FILE`, `SOURCE_LIBRARY`, `SOURCE_MEMBER`, `SOURCE_TIMESTAMP`) | CAT | `SOURCE_TIMESTAMP` é a data da última actualización do membro **no momento de crear o obxecto** | Confirmado (Doc 7.4). **Limitación:** devolve NULL para obxectos compilados con CRTBNDxxx, e IBM remite a `BOUND_MODULE_INFO` (Confirmado, Db2 for i team en IBM Ideas) |

### B4.3 Ficheiros fonte

| Feito | Fonte | Detalle | Etiqueta |
|---|---|---|---|
| Que ficheiros son fonte | CAT | `QSYS2.SYSFILES`, `FILE_TYPE = 'SOURCE'` | Confirmado (Doc 7.4). En SARTST/QRPGLESRC observouse `FILE_TYPE = SOURCE`: Probado (transcrito). Dispoñibilidade da vista por PTF: Pendente (marcada "Start of change") |
| Lonxitude de rexistro, CCSID común, número de membros | CAT | `SYSFILES` (`RECORD_LENGTH`, `COMMON_CCSID`, `CONTAINS_MULTIPLE_CCSIDS`, `NUMBER_MEMBERS`) | Probado (transcrito) en SARTST/QRPGLESRC: 110 / 284 / NO / 6 |
| Definición dos campos (`SRCSEQ`, `SRCDAT`, `SRCDTA`) | CAT | `SYSCOLUMNS` | Confirmado (Doc 7.4) para as columnas. Valores: Pendente (F1-01 Q2) |
| Ficheiros fonte fóra das bibliotecas do ámbito (p. ex. copias en QGPL) | — | Non se inventarían automaticamente. Unha referencia a eles quedará `EXTERNAL` ou `UNRESOLVED` | Proposta |

### B4.4 Membros fonte

| Feito | Fonte | Detalle | Etiqueta |
|---|---|---|---|
| Lista de membros por ficheiro fonte | CAT | `SYSPARTITIONSTAT` (dispoñible) ou `SYSMEMBERSTAT` | `SYSMEMBERSTAT` require 7.5 PTF Group nivel 7 / 7.4 PTF Group nivel 28: Confirmado (Doc). Columnas de `SYSPARTITIONSTAT` no laboratorio: Probado (transcrito). Documentación 7.4 de `SYSPARTITIONSTAT`: CD-R |
| Filas válidas e eliminadas | CAT | `NUMBER_ROWS`, `NUMBER_DELETED_ROWS` | Igual. Se a estatística está sempre actualizada: Pendente |
| Última actualización do fonte | CAT | `LAST_SOURCE_UPDATE_TIMESTAMP` (NULL se non é ficheiro fonte) | Columna confirmada en `SYSMEMBERSTAT` (Doc 7.6). Que operacións a actualizan: Pendente (Inv. 6.8.1 §26.3.1, nivel 3) |
| Autoridade necesaria | CAT | \*EXECUTE sobre a biblioteca e \*OBJOPR sobre o ficheiro. Sen outra autoridade de datos, a información do membro é parcial | Confirmado (Doc, `SYSMEMBERSTAT`) |
| **Contido do membro** | **OP** | Método de B3.2 | **Pendente** (PoC-T, F1-01) |

### B4.5 Tipos de fonte

| Feito | Fonte | Detalle | Etiqueta |
|---|---|---|---|
| Tipo declarado do membro (`SOURCE_TYPE`, p. ex. RPGLE) | CAT | `SYSPARTITIONSTAT`/`SYSMEMBERSTAT` | Probado (transcrito): T01 = RPGLE (baixo a interpretación I-2 de B-16) |
| **Dialecto real** (RPG III, RPG IV fixed/free/mixto, CLP, CLLE) | **Análise** | Detector fóra de liña sobre os bytes capturados | **Non é inventario.** O tipo declarado é unha evidencia, non a verdade (H-05 da v0.1) |

### B4.6 Programas compilados

| Feito | Fonte | Detalle | Etiqueta |
|---|---|---|---|
| Lista de \*PGM e \*SRVPGM | CAT | `OBJECT_STATISTICS(lib, '*PGM *SRVPGM')` | Confirmado (Doc) |
| OPM ou ILE, atributo (RPG, RPGLE, CLP…), creación, release obxectivo, release de creación | CAT | `PROGRAM_INFO`: `PROGRAM_TYPE`, `PROGRAM_ATTRIBUTE`, `CREATE_TIMESTAMP`, `TARGET_RELEASE`, `RELEASE_CREATED_ON` | Confirmado (Doc 7.4) |
| Fonte do programa | CAT | `PROGRAM_INFO.SOURCE_FILE_LIBRARY`, `SOURCE_FILE`, `SOURCE_FILE_MEMBER`, `SOURCE_FILE_CHANGE_TIMESTAMP` **só para OPM** | Confirmado (Doc 7.4) |
| Opcións de creación dispoñibles | CAT | `OPTIMIZATION`, `LOG_COMMANDS`, `FIX_DECIMAL_DATA`, `SORT_SEQUENCE*`, `LANGUAGE_ID`, `COMPILER_ID`… e, para OPM con SQL, `SQL_NAMING`, `SQL_DEFAULT_SCHEMA`, `SQL_PACKAGE*`… | Confirmado (Doc 7.4). Selección para o MVP: Proposta (§B4.8) |
| Autoridade | CAT | \*EXECUTE sobre a biblioteca e \*READ sobre o programa | Confirmado (Doc 7.4) |

### B4.7 Módulos e programas de servizo

| Feito | Fonte | Detalle | Etiqueta |
|---|---|---|---|
| Módulos ligados a cada \*PGM/\*SRVPGM ILE, co seu fonte | CAT | `BOUND_MODULE_INFO`: `SOURCE_FILE_LIBRARY`, `SOURCE_FILE`, `SOURCE_FILE_MEMBER`, `SOURCE_STREAM_FILE_PATH`, `SOURCE_CHANGE_TIMESTAMP` | Columnas confirmadas (Doc 7.4 e Db2 for i team). Base en 7.5; **SF99704 nivel 4 en 7.4**: Confirmado (Doc) |
| \*SRVPGM ligados a cada programa | CAT | `BOUND_SRVPGM_INFO` | Mesmo requisito de PTF: Confirmado (Doc) |
| Exportacións e importacións | CAT | `PROGRAM_EXPORT_IMPORT_INFO` | 7.4 SF99704 nivel 4: Confirmado (Doc). Fóra do primeiro inventario (Proposta) |
| Importacións resoltas | CAT | `PROGRAM_RESOLVED_IMPORTS` | **Non soportado en 7.4 nin en 7.5** (só 7.6): Confirmado (Doc). Non se usa |
| \*MODULE soltos en biblioteca (non ligados) | CAT + NV | Aparecen en `OBJECT_STATISTICS`. O seu detalle de fonte **non está nas vistas `BOUND_*`** (Inferido: só describen módulos ligados) | Detalle: Pendente (comando ou API de módulo sen verificar) |

### B4.8 Metadatos de compilación

| Feito | Dispoñible por catálogo? | Etiqueta |
|---|---|---|
| Release obxectivo e de creación, data de creación | Si (`PROGRAM_INFO`) | Confirmado (Doc) |
| Fonte declarado e a súa data **no momento da compilación** | Si, con matices: OPM por `PROGRAM_INFO`; ILE por `BOUND_MODULE_INFO`; `OBJECT_STATISTICS` NULL con CRTBNDxxx | Confirmado (Doc) |
| Texto íntegro da orde de compilación, defines, library list e current library, PTF do compilador, opcións de listing | **Non identificados en catálogos** | Pendente (= PV-19 de GOLD-FULL). Sen eles, ningunha vista de IDOCTOR pode ser `EVIDENCED` (GOLD-FULL 10.1) |
| Listing da compilación | Non, salvo que se conservase en spool ou noutro sitio | Fóra do inventario |

### B4.9 Referencias compiladas (non entran no primeiro inventario de IDOCTOR)

| Feito | Fonte | Modo | Etiqueta |
|---|---|---|---|
| Ficheiros, programas e áreas de datos referenciados por un obxecto compilado | **OP**: `DSPPGMREF` con OUTPUT(\*OUTFILE) ou \*PRINT | Só LAB | Non hai API para obter a saída de DSPPGMREF (petición aberta en IBM Ideas, nov. 2025) |
| Equivalente sen crear obxectos | **Non identificado** | — | Pendente. Mentres non exista: `UNAVAILABLE_BY_POLICY` en IDOCTOR |

### B4.10 Cobertura e erros de autorización

Para **cada** operación de inventario rexístrase:

| Dato | Orixe |
|---|---|
| SQLSTATE e SQLCODE finais, e todos os avisos (`01548` e outros) | Canle (K-6) |
| Filas devoltas | Canle |
| Ámbito pedido (biblioteca, tipos) | Orde |
| Estado de cobertura (§B5.7) | Derivado |
| Mensaxe literal | Canle |

Regras (Proposta):
- Un aviso 01548 marca a operación como `PARTIAL`. Nunca se presenta como completa.
- Unha biblioteca que non aparece **non** se rexistra como inexistente se a consulta podería ter omitido filas por autoridade: `UNKNOWN`.
- O mesmo aviso 01548 tamén pode aparecer cando unha función do sistema consulta esquemas aos que o usuario non ten acceso, sen afectar ao ámbito pedido (Confirmado, Doc IBM Support). Por iso **o aviso non indica que obxecto falta**: rexístrase e a cobertura queda parcial, sen atribución.

### B4.11 Resumo do alcance

| Inclúese no primeiro inventario | Exclúese |
|---|---|
| B4.1–B4.8 e B4.10, sobre as bibliotecas do perfil | Contido dos membros (vai na capacidade de lectura, despois de PoC-T) |
| Perfil de capacidades: release, grupos PTF, existencia de cada vista e columna (P0) | Referencias compiladas en IDOCTOR (B4.9) |
| — | IASP, IFS fóra de QSYS.LIB, DDS, \*CMD, áreas de datos (salvo como obxectos do inventario xeral) |

## B5. Modelo de dominio (detallado)

**Principio:** adóptase a nomenclatura de GOLD-FULL v0.1.3 §2 e de Inv. 6.8.1 §21–22. Só se engade o que esas especificacións non cobren. Cada entidade indica a súa orixe.

### B5.1 Identidade do sistema

| Concepto | Definición | Orixe | Etiqueta |
|---|---|---|---|
| `SystemId` | Identificador **lóxico** asignado por nós (`IBMIFP`, `IDOCTOR`). Estable aínda que o sistema cambie de nome ou de enderezo | Novo | Proposta |
| `ObservedSystemIdentity` | O que devolve o sistema nunha sesión: nome do sistema e, se está dispoñible, número de serie e partición. Cada valor leva a canle e a orde que o obtiveron | Novo | Fonte concreta: Pendente. Candidatos: `QSYS2.SYSTEM_STATUS_INFO`, que devolve número de serie e número de serie virtual desde 7.5 SF99950 nivel 5 / 7.4 SF99704 nivel 26 (Confirmado, Doc); nome de host ou nome de RDB (Pendente) |
| `SystemProfile` | Release, grupos PTF instalados (p. ex. `QSYS2.GROUP_PTF_INFO`), CCSID do traballo, servizos e columnas dispoñibles. Pertence a unha `ExtractionRun` | RESEARCH_BASELINE §2.4 | Proposta |
| `Capability` | (capacidade, estado ∈ {AVAILABLE, UNAVAILABLE, UNAUTHORIZED, UNAVAILABLE_BY_POLICY, UNKNOWN}, evidencia) | RESEARCH_BASELINE §2.4 + `UNAVAILABLE_BY_POLICY` | Proposta |

**Regra:** a identidade observada non substitúe ao `SystemId`; compróbao. Se un sistema se reinstala co mesmo nome e outro número de serie, iso é unha discrepancia de identidade que debe decidir unha persoa.

### B5.2 Identidade dos obxectos

| Concepto | Definición | Orixe | Etiqueta |
|---|---|---|---|
| `ObjectKey` | (SystemId, namespace/ASP, biblioteca, nome, tipo). Identidade lóxica | Coherente co UnitId de GOLD-FULL 2.2 | Proposta |
| `ObjectIncarnation` | `ObjectKey` + data de creación observada. Distingue un obxecto borrado e recreado co mesmo nome | Novo | Proposta. Que a recreación cambie a data de creación: Inferido. Que unha restauración a conserve: **Pendente** (unha restauración podería producir a mesma encarnación con contido distinto) |
| `ObjectObservation` | Atributos observados dunha encarnación nunha `ExtractionRun` (texto, propietario, data de cambio, atributo, fonte declarado…) | Novo | Proposta |

**Regras:**
- Dúas observacións coa mesma encarnación e datos distintos non se fusionan: son dúas observacións.
- O nome non é identidade global: o mesmo nome en dúas bibliotecas son dous obxectos (VALIDATION_AND_TEST_PLAN §5).

### B5.3 Identidade dos membros fonte e das súas versións

Reutilízase o modelo de Inv. 6.8.1 §22.1 e GOLD-FULL 2.2, sen cambios:

| Concepto | Definición | Orixe |
|---|---|---|
| `UnitId` | Enderezo lóxico do membro (sistema, namespace/ASP, biblioteca, ficheiro, membro) | GOLD-FULL 2.2 |
| `SourceCapture` (`CaptureId`) | Evento de captura: UnitId, método e versión, ferramenta, data e hora, CCSID do traballo, resultado | Inv. 6.8.1 §22.1 (B-10) |
| `UnitVersionId` | H-SOURCE-BYTES dos bytes de `SRCDTA` capturados, coa regra `HSB-FIXED-L` ou `HSB-LENPREFIX-U32BE` incluída na entrada do hash | Inv. 6.8.1 §26.5.1 |
| Estados de identidade | `CAPTURE_METHOD_UNVALIDATED`, `PROVISIONAL_LENGTH_UNKNOWN`, `ENCODING_UNVALIDATED` | Inv. 6.8.1 §22.1.1, §26.5.1 |

**Engádese (Proposta):**

| Concepto | Definición |
|---|---|
| `MemberObservation` | Metadatos de catálogo do membro nunha `ExtractionRun` (tipo, filas, eliminadas, datas). **Non é unha versión do contido**: dúas observacións co mesmo `LAST_SOURCE_UPDATE_TIMESTAMP` non proban os mesmos bytes |
| `CaptureMethodValidation` | Ligazón entre un método de captura (por exemplo M-2 ou M-3), o sistema, o CCSID e o resultado da súa validación (C-1/C-4 de F1-01b ou K-2/K-4 de PoC-T). Un método validado en IBMIFP **non** queda validado en IDOCTOR: hai que repetir a validación alí só se o permite o modo |

**Consecuencia para IDOCTOR (Inferido):** en modo estrito non se pode crear un membro de bytes coñecidos. Polo tanto, a validación do método en IDOCTOR só pode chegar a "**método validado noutro sistema, mesmo release ou distinto, mesmo CCSID ou distinto**". As `UnitVersionId` de IDOCTOR levarán un estado que o diga, por exemplo `CAPTURE_METHOD_VALIDATED_ELSEWHERE` (Proposta de nome).

### B5.4 Extracción e snapshot

| Concepto | Definición | Etiqueta |
|---|---|---|
| `ExtractionRun` | Unha sesión de extracción: perfil, identidade observada, modo, versión da ferramenta, provedores usados, inicio e fin, estado | Proposta |
| `ExtractionStep` | Unha operación permitida: tipo, parámetros, texto exacto enviado, canle, resultado literal, avisos, duración | Proposta |
| `Snapshot` | Conxunto inmutable de artefactos dunha `ExtractionRun`: un manifesto con hash de cada artefacto e un hash do manifesto | Proposta |
| `RawArtifact` | Saída nativa sen normalizar (resultado de catálogo, saída de orde, bytes de captura), co seu hash | Equivalente a H-HEXDUMP para capturas (Inv. 6.8.1 §26.5) |

**Regras:**
- Un snapshot non se modifica. Unha corrección é unha `ExtractionRun` nova.
- A normalización produce artefactos derivados que referencian o `RawArtifact` e a versión da regra (Inv. 6.8.1 §7.2.1). Nunca o substitúen.
- Un `ExtractionStep` fallido consérvase igual que un correcto.

### B5.5 Evidencias

| Atributo | Valores | Etiqueta |
|---|---|---|
| `kind` | `CATALOG_ROW`, `COMMAND_OUTPUT`, `SOURCE_SPAN`, `COMPILED_REFERENCE`, `COMPILER_LISTING`, `HUMAN_DECLARATION`, `DERIVED` | Proposta |
| `preservation` | `PRIMARY_PRESERVED` (artefacto orixinal con hash) / `TRANSCRIBED` (copiado por unha persoa) / `DECLARED` (afirmación sen artefacto) | Proposta, tirada da lección de B-16 (27.1) |
| `locator` | Para `SOURCE_SPAN`: SourcePos en bytes de GOLD-FULL 2.2 (UnitId, UnitVersionId, segmentos). Para catálogos: `ExtractionStep` + fila + columnas | GOLD-FULL 2.2 + Proposta |
| `produced_by` | Proceso, regra e versión | GOLD-FULL 3.2 |

**Regra:** ningún resultado `RESOLVED` pode apoiarse só en evidencias `TRANSCRIBED` ou `DECLARED`. Etiqueta: Proposta.

### B5.6 Referencias, dependencias e estados de resolución

Cinco capas que **nunca** se mesturan (RESEARCH_BASELINE §4.1):

| Capa | Entidade | Exemplo | Orixe |
|---|---|---|---|
| 1. Referencia declarada | `SourceReference`: feito do fonte, con SubjectLocator/InstancePos | `CALL 'PGMX'` no membro M, liña L | GOLD-FULL (CALL_SITE, INCLUDE_DIRECTIVE…) |
| 2. Relación de catálogo | `CatalogRelation`: feito do catálogo | O módulo MOD está ligado ao programa P (`BOUND_MODULE_INFO`) | Novo (Proposta) |
| 3. Referencia compilada | `CompiledReference`: o que rexistra o obxecto | P referencia o ficheiro F (`DSPPGMREF`) | Novo (Proposta). Só en modo LAB |
| 4. Dependencia resolta | `Dependency`: aresta entre dous nodos do inventario, cun estado e as súas evidencias | P → \*PGM `LIB/PGMX` | Proposta |
| 5. Destino en execución | **Non se modela** | — | — |

**Estados de resolución** (aplícanse só á capa 4):

| Estado | Condición precisa | Exemplo |
|---|---|---|
| `RESOLVED` | Un destino único no inventario, demostrado con evidencias admisibles **e** baixo un contexto de resolución explícito | `CALL 'LIB/PGMX'` cualificado e `LIB/PGMX` existe no inventario |
| `AMBIGUOUS` | Varios candidatos posibles segundo o contexto | Nome non cualificado presente en dúas bibliotecas do ámbito |
| `UNRESOLVED` | Destino estático coñecido, pero sen candidato no inventario | `CALL 'PGMZ'` sen ningún PGMZ visible |
| `EXTERNAL` | O destino está fóra do ámbito declarado (outra biblioteca, sistema) | Referencia a QSYS ou a unha biblioteca non inventariada |
| `DYNAMIC` | O destino depende dun valor en tempo de execución | `CALL VARPGM` |
| `UNSUPPORTED` | A construción non a soporta o parser nin o resolver | Dialecto ou construción fóra da matriz de soporte |
| `INFERRED` | Resultado dunha regra non demostrativa (heurística). **Nunca** se presenta como RESOLVED nin entra en consultas incondicionais | Reservado; no MVP non hai ningunha regra deste tipo |
| `UNKNOWN` | Non se puido determinar por falta de datos (autoridade, cobertura parcial, extracción fallida) | Biblioteca con 01548 que podería conter o destino |

**Contexto de resolución (Proposta):**
- Cada `Dependency` leva un `ResolutionContext`: ámbito de bibliotecas e, se se usa, unha **library list suposta** e declarada.
- Un `RESOLVED` baixo unha library list suposta é **condicional**: nunca se mostra igual que un cualificado.
- Isto aplica á resolución a mesma idea que `SOURCE_VALIDITY` aplica á estrutura (GOLD-FULL 10.1–10.2): as condicións van no resultado e as consultas incondicionais exclúen os condicionais.

### B5.7 Cobertura da análise

| Concepto | Definición | Etiqueta |
|---|---|---|
| `CoverageRecord` | (ExtractionRun ou AnalysisRun, ámbito, capacidade, estado, contas, evidencias) | Proposta |
| Estados | `COMPLETE`, `PARTIAL`, `UNAUTHORIZED`, `UNAVAILABLE`, `UNAVAILABLE_BY_POLICY`, `FAILED`, `NOT_ATTEMPTED` | Proposta (aliñado co vocabulario de cobertura de GOLD-FULL 4.4) |
| Ámbitos | Sistema → biblioteca → ficheiro → membro; capacidades: inventario, metadatos de programa, módulos, lectura de membro, parsing, resolución | Proposta |

**Regras:**
- A cobertura dun nivel non pode ser `COMPLETE` se algún fillo non o é.
- A UI mostra a cobertura xunto a cada lista e a cada grafo.
- Unha dependencia non pode dar por demostrada a ausencia dunha aresta (por exemplo, "ninguén chama a P") se a cobertura das orixes posibles non é `COMPLETE`. Isto é a forma, no grafo, de "ausencia ≠ negación" (GOLD-FULL 3.4).

### B5.8 Relación entre fonte e obxecto compilado

Dous niveis distintos, que non se confunden:

**(a) Ligazón por protocolo** (GOLD-FULL e Inv. 6.8.1 §21.11), sen cambios:

| Estado | Onde se pode conseguir |
|---|---|
| `ESTABLISHED_BY_PROTOCOL` | Só nunha compilación **futura** controlada por nós: captura antes e despois. **Só no laboratorio** |
| `RETROSPECTIVELY_CONSISTENT` | Con evidencia posterior coherente, sen demostración (Inv. 6.8.1 §26.7.6) |
| `UNLINKED` | Sen evidencia |

**(b) Correspondencia de catálogo** (nova, Proposta) para obxectos que non compilamos nós, como todos os de IDOCTOR:

| Estado | Condición |
|---|---|
| `NO_SOURCE_RECORDED` | O obxecto non rexistra fonte (ou NULL, como con CRTBNDxxx en `OBJECT_STATISTICS`), e non hai alternativa (`PROGRAM_INFO` para OPM, `BOUND_MODULE_INFO` para ILE) |
| `DECLARED_SOURCE_MISSING` | Rexistra un fonte que non está no inventario (borrado, outra biblioteca, sen autoridade → distinguir por cobertura) |
| `DECLARED_SOURCE_TIMESTAMP_MATCH` | O fonte declarado existe e a súa data actual de última actualización coincide coa rexistrada no obxecto |
| `DECLARED_SOURCE_CHANGED_AFTER` | O fonte existe e a súa data actual é posterior á rexistrada no obxecto |
| `TIMESTAMP_NOT_COMPARABLE` | Falta algunha das dúas datas ou non se pode establecer que sexan comparables (mesma base temporal: Inv. 6.8.1 §26.7.5, CT-1..CT-4) |
| `SOURCE_WITHOUT_OBJECT` | Membro sen ningún obxecto que o declare (estado do membro, non do obxecto) |

**Límites (Inferido, coherente con Inv. 6.8.1 §26.7.6):**
- `DECLARED_SOURCE_TIMESTAMP_MATCH` **non** demostra identidade de bytes: unha modificación seguida dunha reversión, ou unha vía de cambio que non actualice a data, non se detectan.
- Que as datas comparadas teñan a mesma semántica (a data do obxecto vén da última actualización do membro no momento da compilación; a do membro, de `LAST_SOURCE_UPDATE_TIMESTAMP`) está documentado para `OBJECT_STATISTICS` (Doc 7.4). Para `PROGRAM_INFO` e `BOUND_MODULE_INFO` é **Pendente**.
- En IDOCTOR o máximo alcanzable é (b). Ningunha vista de IDOCTOR será `EVIDENCED` mentres PV-19 estea aberto (GOLD-FULL 10.1).

### B5.9 Diagrama de relacións

```
SystemId ──< ExtractionRun >── Snapshot ──< RawArtifact
   │              │  └──< ExtractionStep ──< Evidence(CATALOG_ROW | COMMAND_OUTPUT)
   │              ├──< SystemProfile, Capability, CoverageRecord
   │              ├──< ObjectObservation >── ObjectIncarnation >── ObjectKey
   │              └──< MemberObservation >── UnitId
   │                         SourceCapture ──> UnitVersionId (+ estado do método)
   │
AnalysisRun (sobre un Snapshot; versión do analizador, parsers e configuración)
   ├──< SourceReference (SubjectLocator / InstancePos)        ─┐
   ├──< CatalogRelation                                         ├─> Dependency (estado + ResolutionContext) ──< Evidence
   ├──< CompiledReference (só LAB)                             ─┘
   ├──< SourceObjectCorrespondence (catálogo)   /  compiled_version_link (protocolo, só LAB)
   └──< CoverageRecord, Diagnostic
```

## B6. Seguridade: operacións, obxectos temporais e modo estrito

### B6.1 Clases de efecto

| Clase | Definición | LAB | STRICT_READ_ONLY |
|---|---|---|---|
| E0 | Sen obxectos nin ficheiros creados por nós. Efectos internos do sistema que non controlamos (traballo, rexistro do traballo, auditoría, caché de plans) | Permitido | Permitido; os efectos internos declárase que existen |
| E1 | Crea obxectos temporais só no **QTEMP** do propio traballo | Permitido | **Prohibido** |
| E2 | Crea artefactos fóra de bibliotecas, pero no sistema: spool, ficheiros IFS, paquetes SQL, historial | Permitido se se rexistra | **Prohibido** |
| E3 | Crea ou modifica obxectos en bibliotecas persistentes | Só en bibliotecas de laboratorio autorizadas | **Prohibido** |

Proposta. A v0.1 permitía QTEMP en IDOCTOR se se autorizaba; **a v0.2 non o permite en modo estrito**, de acordo coa túa indicación.

### B6.2 Inventario de operacións

| Operación | Clase | Detalle | Etiqueta | Como evitala en modo estrito |
|---|---|---|---|---|
| SELECT sobre catálogos e servizos (`OBJECT_STATISTICS`, `SYSFILES`, `SYSPARTITIONSTAT`, `PROGRAM_INFO`, `BOUND_*`) | E0 | Lectura | Inferido | Non require evitala |
| Conexión JDBC (JTOpen) | E0 ou **E2** | Pode crear paquetes SQL se o *extended dynamic* está activo | Pendente: o valor por defecto de *extended dynamic* non se verificou nesta sesión | Fixar explicitamente *extended dynamic* desactivado e comprobalo coa proba de pegada |
| `CREATE ALIAS` na biblioteca analizada (R-SQL-HEX) | **E3** | Obxecto persistente. Xa existe `SARTST/T01_ALIAS` | Probado (transcrito) | Prohibido. Usar M-2, M-3, M-4 ou M-5 se pasan K-1/K-2 |
| `CREATE ALIAS` en QTEMP (M-1q) | E1 | Desaparece ao rematar o traballo | Inferido | Prohibido. Mesma alternativa |
| `DSPPGMREF … OUTPUT(*OUTFILE) OUTFILE(QTEMP/…)` | E1 | Ficheiro temporal | Confirmado (Doc: o formato do outfile é QWHDRPPR) | **Non hai alternativa coñecida sen obxectos**: capacidade `UNAVAILABLE_BY_POLICY` |
| `DSPPGMREF … OUTPUT(*PRINT)` | E2 | Spool | Confirmado (Doc) | Prohibido |
| `DSPFD`, `DSPOBJD` a outfile | E1 | — | Confirmado (Doc) | Substituír por catálogos (§B4) |
| `Rfile -r` por SSH (M-2) | E0 (Inferido) | Lectura por rexistro | Pendente: proba de pegada | — |
| `IFS_READ_BINARY` sobre QSYS.LIB (M-3) | E0 (Inferido) | Lectura | Pendente | — |
| JTOpen record-level ou fluxo IFS (M-4, M-5) | E0 (Inferido) | Lectura | Pendente | — |
| Sesión SSH **interactiva** | **E2** (Hipótese) | Pode escribir historial no directorio persoal (IFS) | Pendente | Usar só ordes non interactivas e comprobalo coa proba de pegada |
| Ordes CL que só mostran información por SSH (`system "…"`) | Depende da orde | Moitas ordes de visualización escriben en spool se non son interactivas | Inferido | Non se usan en modo estrito salvo validación individual |
| Compilar, crear membros, `CAPTST01` | E3 | — | — | Só no laboratorio |

### B6.3 Política de modo estrito (Proposta)

1. Só operacións E0 cuxa pegada se probase no laboratorio (K-1).
2. Ningunha orde construída a partir de texto libre: só tipos de operación pechados, con validación de nomes IBM i e SQL con parámetros (v0.1 §B3).
3. As capacidades sen método E0 quedan `UNAVAILABLE_BY_POLICY` e a UI móstrao. Non se ocultan.
4. Cada sesión deixa un rexistro local de operacións, sen credenciais.

### B6.4 O límite real: o perfil SARARB

A allowlist é un control do noso cliente. Co shell SSH, o perfil SARARB pode executar calquera cousa que a súa autoridade permita.

Proposta para IDOCTOR:
- coñecer as clases especiais de SARARB (por exemplo, se ten \*ALLOBJ);
- valorar co responsable un perfil técnico dedicado, só con autoridade de lectura sobre SI5\*.

A ferramenta non cambia nada disto. Só o documenta.

### B6.5 Proba de pegada (no laboratorio)

| Comprobación | Antes e despois de cada método | Etiqueta |
|---|---|---|
| Obxectos nas bibliotecas do ámbito e en QGPL (paquetes SQL) | `OBJECT_STATISTICS` e comparación de listas | Proposta |
| Ficheiros no directorio persoal do usuario e en /tmp | Listaxe do IFS (servizo SQL do IFS ou orde) | Proposta; método Pendente |
| Spool do usuario | Servizo SQL ou orde de traballo co spool | Proposta; método Pendente |
| QTEMP | Non é observable desde outro traballo. Por iso, para M-1q, a pegada E1 dedúcese da definición, non da observación | Inferido |
| Auditoría | Fóra da proba (efecto E0 declarado) | — |

Resultado por método: `NO_FOOTPRINT_OBSERVED` / `FOOTPRINT_OBSERVED(lista)` / `NOT_OBSERVABLE(motivo)`. Só `NO_FOOTPRINT_OBSERVED` permite o uso en modo estrito. Iso **non demostra** ausencia absoluta de efectos, só que non se observaron nas comprobacións feitas.

## B7. Que construímos, que reutilizamos e que require probas reais

Mantense a táboa B9 da v0.1, con estes cambios:
- A conectividade pasa a ser "un provedor por capacidade, decidido por PoC-T".
- O modelo de identidade e evidencia **reutiliza GOLD-FULL e 6.8.1**.

| Proba | Máquina | Depende de |
|---|---|---|
| P-00a..d (identidade) | Ambas, só lectura | — |
| P0 de catálogos (columnas dispoñibles) | IBMIFP; despois IDOCTOR | P-00 |
| PoC-T (B3) | IBMIFP | P-00; paso 0 de F1-01; decisión sobre o membro de validación |
| Proba de pegada (B6.5) | IBMIFP | PoC-T |
| Inventario completo de SARTST (= Q1 de F1-01) | IBMIFP | P0 |
| Inventario de SI5\* en modo estrito | IDOCTOR | Todo o anterior + autorización |

## B8. Pila tecnolóxica (sen cambios de fondo)

| Elemento | Proposta | Cambio respecto da v0.1 |
|---|---|---|
| Backend | Java 21, monólito modular | Xa non depende de JTOpen. Se gaña SSH, Java segue sendo válido: cliente SSH externo (OpenSSH do PC) ou unha libraría SSH de Java (sen avaliar, Pendente) |
| Persistencia | SQLite | — |
| Frontend / grafos | React + TS + Vite / Cytoscape.js | — |
| Parsers | Segundo a PoC de Inv. 6.8.1 | — |
| Node | Só se un parser o require | — |

## B9. Condicións para pechar a arquitectura e comezar o Compoñente 1

Non se escribe código ata que se cumpra todo isto:

| # | Condición | Estado |
|---|---|---|
| 1 | P-00 executado, con identidades distintas rexistradas | Pendente |
| 2 | Aliases SSH separados por máquina (H-01) | Pendente |
| 3 | P0 de catálogos en IBMIFP | Pendente (en parte transcrito en B-16) |
| 4 | PoC-T executada e decisión D-02/D-04 por capacidade | Pendente |
| 5 | Proba de pegada dos métodos candidatos | Pendente |
| 6 | Aprobación deste modelo de dominio (B5) como extensión de GOLD-FULL/6.8.1 | **Pendente da túa revisión** |
| 7 | Decisión sobre a autorización en IDOCTOR (modo estrito, perfil SARARB) | Pendente |

O Compoñente 1 segue sendo o mesmo: perfís con garda de identidade, perfil de capacidades e inventario (B4) cara a un snapshot. Pero o seu alcance concreto **depende das condicións 3–5**.

## Cuestións abertas

1. Reutilizar `CAPTST01` (F1-01b) como membro de validación de PoC-T, ou crear un membro propio?
2. Hai servidor SSH en IBMIFP? (F-05)
3. Desde o PC chégase ao servidor de base de datos de IDOCTOR? (F-09)
4. Que clases especiais ten SARARB? Pódese ter un perfil técnico só de lectura?
5. Acéptase que, en IDOCTOR, as referencias compiladas (`DSPPGMREF`) queden `UNAVAILABLE_BY_POLICY`?
6. Que fonte de identidade do sistema preferes como obrigatoria: nome, número de serie ou ambos?
7. IDOCTOR/SI5\* e BRUGAROLAS: hai algunha relación? (C-01, F-10)

## Actualización do estado do proxecto

- **Novos feitos confirmados (usuaria):** F-01..F-04 (IBMIFP = laboratorio 7.4; IDOCTOR = 7.5 con SI5\*; `miibmi` → IDOCTOR; SSH de lectura funcional en IDOCTOR).
- **Novos feitos confirmados (Doc, 27-11-2026):**
  - en `PROGRAM_INFO` (7.4), as columnas de fonte e a súa data só aplican a OPM, e a vista require \*EXECUTE sobre a biblioteca e \*READ sobre o programa;
  - `OBJECT_STATISTICS.SOURCE_TIMESTAMP` é a data de actualización do membro no momento da creación, e é NULL con CRTBNDxxx; o fonte dos módulos ILE está en `BOUND_MODULE_INFO`;
  - `OBJECT_STATISTICS('*ALLSIMPLE','*LIB')` é a consulta recomendada por IBM para listar bibliotecas;
  - `SYSMEMBERSTAT` require \*EXECUTE e \*OBJOPR, e devolve datos parciais sen outra autoridade de datos;
  - `IFS_READ_BINARY` documenta autoridade para obxectos de QSYS.LIB.
- **Decisións propostas:** modos LAB/STRICT, sen QTEMP en modo estrito; PoC-T con portas K-1, K-2, K-4 e K-6; provedor por capacidade; modelo B5 como extensión de GOLD-FULL/6.8.1; `ObjectIncarnation`; correspondencia de catálogo fonte↔obxecto; `preservation` nas evidencias.
- **Decisión descartada (rexistrada):** v0.1 D-02 (JTOpen como transporte principal) e v0.1 D-03 (QTEMP permitido en IDOCTOR con autorización).
- **Hipóteses novas:** historial SSH como pegada E2; pegada E0 de M-2..M-5; *extended dynamic* desactivado por defecto.
- **Ficheiros a actualizar:**
  - `PROJECT_SPECIFICATION.md`: máquinas IBMIFP/IDOCTOR e C-01;
  - `DECISIONS_AND_OPEN_QUESTIONS.md`: D-02/D-04 abertas con PoC-T, D-10, D-11, R17–R19;
  - `VALIDATION_AND_TEST_PLAN.md`: P-00, PoC-T e proba de pegada.
- **Seguinte paso recomendado:** P-00, e despois renomear os aliases SSH.

## Fontes (consultadas o 27-11-2026)

- IBM Documentation 7.4 — *PROGRAM_INFO view*: https://www.ibm.com/support/knowledgecenter/ssw_ibm_i_74/rzajq/rzajqviewprograminfo.htm
- IBM Documentation 7.4 — *OBJECT_STATISTICS table function*: https://www.ibm.com/support/knowledgecenter/ssw_ibm_i_74/rzajq/rzajqudfobjectstat.htm
- IBM Documentation 7.2 — *OBJECT_STATISTICS* (autoridade e 01548): https://www.ibm.com/support/knowledgecenter/ssw_ibm_i_72/rzajq/rzajqudfobjectstat.htm
- IBM Support — *IBM i SQL Services information* (lista de bibliotecas con `*ALLSIMPLE`): https://www.ibm.com/support/pages/node/7235711
- IBM Support — 01548 en funcións do sistema: https://www.ibm.com/support/pages/node/687139
- IBM Ideas IBMI-I-3676 — fonte en `OBJECT_STATISTICS` e `BOUND_MODULE_INFO` (resposta do Db2 for i team): https://ibm-power-systems.ideas.ibm.com/ideas/IBMI-I-3676
- IBM Documentation 7.4 — *BOUND_MODULE_INFO view*: https://www.ibm.com/support/knowledgecenter/ssw_ibm_i_74/rzajq/rzajqviewboundmodule.htm
- IBM Support — *IBM i Services (SQL)* (dispoñibilidade por release e PTF): https://www.ibm.com/support/pages/ibm-i-services-sql
- IBM Documentation 7.6 — *SYSMEMBERSTAT view*: https://www.ibm.com/support/knowledgecenter/ssw_ibm_i_76/rzajq/rzajqviewsysmemberstat.htm
- IBM Ideas IBMI-I-3946 — PTF de `SYSMEMBERSTAT`: https://ibm-power-systems.ideas.ibm.com/ideas/IBMI-I-3946
- IBM Documentation 7.4 — *SYSFILES view*: https://www.ibm.com/support/knowledgecenter/ssw_ibm_i_74/rzajq/rzajqviewsysfiles.htm
- IBM Support — *QSYS2.SYSTEM_STATUS_INFO*: https://www.ibm.com/support/pages/qsys2systemstatusinfo
- IBM Documentation 7.4 — *IFS_READ table functions*: https://www.ibm.com/support/knowledgecenter/ssw_ibm_i_74/rzajq/rzajqudfifsread.htm
- IBM Documentation 7.4 — *Rfile*: https://www.ibm.com/support/knowledgecenter/ssw_ibm_i_74/rzahz/rzahzrfile.htm
- IBM Documentation 7.1 — *Qshell db2 utility*: https://www.ibm.com/support/knowledgecenter/ssw_ibm_i_71/rzahz/rzahzdb2utility.htm
- IBM Documentation 7.4 — *DSPPGMREF*: https://www.ibm.com/docs/hu/ssw_ibm_i_74/cl/dsppgmref.htm
- IBM Ideas IBMI-I-4732 — petición de API para DSPPGMREF: https://ibm-power-systems.ideas.ibm.com/ideas/IBMI-I-4732
- IBM Documentation 7.4 — *Port numbers for host servers*: https://www.ibm.com/support/knowledgecenter/ssw_ibm_i_74/rzajr/rzajrservicesandports.htm
- IBM Toolbox for Java — *JDBC properties* (o valor por defecto de *extended dynamic* está pendente de cotexo): https://jt400.sourceforge.net/com/ibm/as400/access/doc-files/JDBCProperties.html