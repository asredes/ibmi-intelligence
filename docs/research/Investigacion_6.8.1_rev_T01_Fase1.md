# Investigación 6.8.1 — Protocolo de validación experimental de GOLD-FULL v0.1.3 (revisado) e preparación da Fase 0

| Campo | Valor |
|---|---|
| Proxecto | IBM i Application Intelligence |
| Data | 2026-11-23 |
| Revisión | 6.8.1 rev. T-01 (2026-11-23): incorpora o resultado real da Fase 0 (secc. 21) e prepara a Fase 1 (secc. 22–25). Precisións localizadas para F1-01 (B-7..B-11) e preparación definitiva de F1-01 (B-12, secc. 26). Cambios nos Anexos A e B |
| Base | GOLD-FULL v0.1.3 (**WORKING DOCUMENT — NOT VALIDATED**); investigacións 6.3.1–6.7.9 |
| Estado deste documento | Protocolo. **Contén un único resultado experimental: a compilación de T-01 (secc. 21).** Os 34 casos do corpus seguen sendo ILL ata executalos. GOLD-FULL v0.1.3 segue sendo **WORKING DOCUMENT — NOT VALIDATED** e non se modifica |

**Etiquetas:**
- **CD**: documentado por IBM, con release e fonte.
- **CD-R**: segundo unha referencia achegada pola usuaria, sen cotexo propio.
- **CD-F**: afirmación dun fabricante.
- **CE**: confirmado experimentalmente. Non se usa neste documento.
- **INF**: inferencia técnica.
- **PV**: pendente de verificar.
- **Proposta**: decisión de deseño.

**Non se fixo investigación documental nova.** As regras IBM citadas proceden das investigacións anteriores, coa súa etiqueta orixinal. Os nomes e parámetros de comandos IBM que aparecen neste protocolo (CRTBNDRPG, CRTRPGMOD, CRTSQLRPGI e parámetros como OPTION, DEFINE, DBGVIEW, TGTRLS, OUTPUT, RPGPPOPT) son **INF**, salvo onde se indique CD: hai que confirmalos coa axuda do comando no propio sistema de laboratorio na Fase 0 (PV-LAB-CMD). Esa comprobación é un experimento trivial, non investigación documental.

---

## 1. Resumo executivo

1. **Primeiro bloqueante: dispor dun IBM i onde se poida compilar.** Sen compilador non hai oráculo e non se pode producir ningún CE sobre o comportamento do compilador. Un sistema de laboratorio propio, un sistema de proba da empresa ou un sistema público (PUB400 citouse en 6.x como candidato; o seu release non está verificado) serven para o corpus sintético. **Nunca para código do cliente.**
2. **Proposta: unha PoC "fío fino" (thin slice) de 34 unidades sintéticas** en catro bloques (14 P + 8 N + 7 A + 5 X; detalle en 5.5).
   - **27 unidades** (P, N e X) entran na avaliación de parsers e da máquina de estados.
   - As **7 unidades A** son preguntas ao compilador que se resolven antes de anotar o golden.
   - Cobre o percorrido completo fonte → captura → entrada → parser → feitos → golden → avaliación para **6 familias** de feitos (DECL.SYMBOL, CALL_SITE, IO_OPERATION, SETS_INDICATOR, CONDITIONED_BY, INCLUDE_DIRECTIVE) e para a máquina de estados estrutural.
   - Quedan fóra deliberadamente: USES, DEFINES, ASSIGN, RECORD_LOCK_INTENT, SQLRPGLE, RPG III e DBCS. As asignacións que aparecen nos fragmentos son só sintaxe auxiliar (4.2).
3. **Inverter a orde habitual: o compilador vai antes que os parsers.** Cada unidade compílase primeiro. O resultado fixa a clase de procedencia (CMP, REJ, EXT) e só despois se anota o golden e se executan os parsers. Así o golden apóiase no oráculo e non nas nosas expectativas.
4. **O compilador demostra pouco, e iso é intencionado.** Pode demostrar que un fonte concreto, nun release, PTF e configuración concretos, se acepta ou se rexeita, con que mensaxes, e que expansión mostra o listing. Non demostra que ningún feito extraído por nós sexa correcto. Os feitos verifícanse contra o listing e a anotación humana, non contra o éxito da compilación.
5. **Que podería pasar a CE na primeira rolda:** só afirmacións **sobre o comportamento do compilador** en casos concretos (END en free, END con MONITOR/FOR-EACH, subrutinas aniñadas, orde de declaracións en LIKE, `/FREE` en `**FREE`, columnas do listing) e afirmacións **sobre o comportamento dos parsers** no corpus. **Ningunha regra de deseño de GOLD-FULL pasa a CE**: as regras de deseño non se "confirman", só se mostra se son aplicables e coherentes cos datos.

---

## 2. Estado actual e límites

| Ámbito | Estado |
|---|---|
| Laboratorio IBM i | **Dispoñible:** máquina IBM i 7.4 independente para probas, separada do sistema do cliente. Fase 0 = **PARTIAL** (secc. 21) |
| Corpus | Ningún ficheiro escrito; ningún compilado |
| Parsers | Candidatos de 6.7.1: JaRIKo (árbore ANTLR, Apache-2.0, CD repositorio), rpgleparser (Apache-2.0, CD repositorio), vscode-rpgle (MIT, só símbolos e referencias), Strumenta (comercial, sen licenza de avaliación), parser propio mínimo (control) |
| Arnés H0–H4 | Deseñado (6.7.1), non implementado |
| GOLD-FULL | v0.1.3, sen validar |

**Límites desta PoC (Proposta):**
- Valida o **método** e un conxunto pequeno de regras concretas. **Non** valida RPG IV en xeral, nin a cobertura en aplicacións reais, nin o rendemento.
- Un corpus sintético **non é representativo** das aplicacións do cliente: as frecuencias e combinacións reais seguen sendo descoñecidas.
- Os resultados son por **release + PTF + configuración**. O mesmo caso noutro release é outro experimento.

---

## 3. Inventario do laboratorio

Columnas:
- **Inflúe:** se pode cambiar a vista ou o resultado.
- **Observable:** se se pode rexistrar no laboratorio, e como.
- **Nivel:** I = imprescindible, R = recomendable, O = opcional.

| Elemento | Inflúe | Observable | Nivel | Notas |
|---|---|---|---|---|
| Acceso a un IBM i con permiso para compilar nunha biblioteca propia | Condición previa | Si/non (Fase 0) | **I** | Compilar crea obxectos e escribe en QTEMP. Está permitido **só** no laboratorio; o principio read-only aplícase aos sistemas do cliente |
| Release do sistema | Si (regras, servizos) | INF: dispoñible con comandos ou servizos do sistema; o método concreto queda para a Fase 0 | **I** | Rexistrar en cada execución |
| Versión do compilador e target release | Si (sintaxe dispoñible) | INF: a cabeceira do listing e o parámetro de release de destino; PV-LAB-CMD | **I** | — |
| PTFs do compilador | Si (p. ex. FOR-EACH en 7.4 require PTF: CD What's New in 7.5; número de PTF PV-08) | INF: inventario de PTF do sistema; a relación PTF → funcionalidade é documental | **I** para os casos dependentes de PTF; R no resto | Sen esta información, un caso como FOR-EACH en 7.4 non é interpretable |
| Opcións de compilación (OPTION, DBGVIEW, OUTPUT, DEFINE…) | Si | Si: son parámetros que nós fixamos; o listing reflíctenas (INF) | **I** | **Perfil de compilación fixo e versionado** para toda a PoC |
| CCSID do ficheiro fonte e do job; conversión | Si (columnas, literais) | Atributos do ficheiro e do job (INF) | **I** | PoC só con SBCS e un único CCSID declarado; H-COORD-1 compróbase aquí |
| Preprocesamento (RPGPPOPT) | Só SQLRPGLE | — | Fóra | SQLRPGLE fóra da PoC |
| Resolución de `/COPY` e `/INCLUDE` | Si | Listing con expansión de copias (INF: opción tipo *SHOWCPY; PV-LAB-CMD) | **I** para o bloque de inclusións | Sempre copias **cualificadas** (ficheiro e membro) para non depender da library list |
| Defines e condicións | Si | Parámetro DEFINE fixado por nós (INF); o listing mostra as liñas activas (PV) | **I** para os casos condicionais | Un único perfil de defines por caso, rexistrado |
| Library list e current library | Si (copias non cualificadas, ficheiros externos) | Si: rexistrable no job (INF) | R | Minimízase cualificando todo; rexístrase igualmente |
| Descricións externas (PF/DDS) | Si (F-spec con E, campos implícitos) | Si: os obxectos créanse no laboratorio | R | Un único PF mínimo para os casos de E/S; level ID rexistrado |
| Acceso aos fontes (membros) | — | Si (6.3.1) | **I** | Captura cos métodos de 6.3.1, que tamén se validan (P1–P10) |
| Acceso aos obxectos compilados | Para SOURCE_VALIDITY = EVIDENCED | Metadatos do obxecto (BOUND_MODULE_INFO, PROGRAM_INFO: CD cos PTF de 6.x) | R | Permite exercitar EVIDENCED (RS-50, RS-60) |
| Listings (spool), mensaxes do job, diagnósticos | **É o oráculo** | INF: spool file do compilador e job log; método de extracción PV | **I** | Conservar o texto íntegro e o seu hash |
| Permisos | Condición | Fase 0 | **I** | Mínimo: crear obxectos, ler e escribir na biblioteca propia, ler spool propio |
| Ferramentas e runtimes dos parsers (JVM para JaRIKo e rpgleparser; Node para vscode-rpgle) | Si (versión do parser) | Si: versión e hash do artefacto | **I** | Executados **fóra** do IBM i, nun contedor fixado |
| Mecanismo de extracción e conservación | Reproducibilidade | Si | **I** | Repositorio de resultados con hashes; o deseño concreto queda fóra deste documento |

---

## 4. Deseño do experimento mínimo

### 4.1 Hipóteses a observar (e só estas)

| ID | Hipótese | Tipo | Que a refutaría |
|---|---|---|---|
| H-A | O percorrido completo é executable e reproducible (as mesmas entradas dan os mesmos FOI e métricas) | Proposta (método) | Diferenzas entre dúas execucións idénticas |
| H-B | A clasificación N2 (fixed/free/directiva/comentario) coincide coa interpretación do compilador nos casos do corpus | INF → CE posible | O listing ou as mensaxes contradín a nosa clasificación |
| H-C | Os SubjectLocator independentes do parser permiten emparellar os feitos de dous parsers distintos co mesmo golden | Proposta | Os mesmos feitos dan FOI distintos por diferenzas de localización imputables ao modelo |
| H-D | A máquina de estados (UNCERTAIN, INVALID, recovery_blocked) produce exactamente as abstencións esperadas | Proposta | Feitos establecidos nunha rexión bloqueada, ou abstencións non previstas |
| H-E | As métricas (M_cons, M_any, cotas) son calculables sobre saídas reais sen casos non contemplados | Proposta | Un candidato real que non encaixa en ningunha etiqueta de 7.4 |
| H-F | Regras concretas do compilador marcadas como PV (END en free, END con MONITOR/FOR-EACH, BEGSR aniñado, LIKE adiante, `/FREE` en `**FREE`) | PV → CE posible | — (o experimento dá a resposta, sexa cal sexa) |

**Asociación hipótese → casos (6.8.1):**

| Hipótese | Casos | Fase |
|---|---|---|
| H-A (percorrido e reproducibilidade) | As 27 unidades avaliables (P, N, X) | 5–6 |
| H-B (N2 fronte ao compilador) | H0 sobre as 34 unidades; especialmente P-01, P-03, P-12, X-04, N-05, N-07, N-08 | 3 |
| H-C (SubjectLocator entre parsers) | P-02, P-10, P-11, X-05, con polo menos dous candidatos | 5–6 |
| H-D (abstencións da máquina de estados) | N-01..N-04, X-01, X-02 | 3, 6 |
| H-E (métricas calculables) | Todas as ComparisonRuns das 27 unidades | 6 |
| H-F (regras PV do compilador) | A-01..A-07, N-01, N-05, N-06 | 1 |

### 4.2 Selección de funcionalidades

| Incluído | Por que (hipótese) |
|---|---|
| C-spec fixed (CHAIN, EXSR, condicionantes, resultantes) | H-B (columnas), SETS_INDICATOR, CONDITIONED_BY fixed |
| Free limitado e `**FREE` | H-B (clasificación) |
| IF/ELSEIF/ELSE/ENDIF | CONDITIONED_BY con chain_record (GF-21) |
| DOW/ENDDO | CONDITIONED_BY DOW_BODY |
| CALLP (EXTPGM/EXTPROC), CALL, EXSR | CALL_SITE: mecanismo e forma |
| CHAIN, READ | IO_OPERATION e SETS_INDICATOR |
| dcl-s, dcl-f, F-spec, D-spec | DECL.SYMBOL; ámbito (MAIN vs PROC) |
| `/COPY` cualificada, repetida e aniñada | INCLUDE_DIRECTIVE, InstancePos (GF-38), G-18 |
| `/IF DEFINED` con define fixado | Vistas condicionais |
| Erros deliberados (END en free, ENDIF sobrante, grupo partido en subrutina, opcode inexistente) | Máquina de estados (H-D, H-F) |
| Unha chamada repetida nunha expresión | OccurrenceSet (GF-19), só nun caso |

**ASSIGN (aclaración 6.8.1):** non é unha familia da PoC. As asignacións dos fragmentos (`n = 1;`, `x = 2;`, `n += 1;`, `x = f(a) + f(a);`, `x = y`) son **sintaxe auxiliar**:
- dan contido válido ás estruturas;
- en N-07, permiten probar a barra + nome;
- en P-14, permiten probar unha chamada nunha expresión.

Non se anotan slots ASSIGN, USES nin DEFINES, e os feitos desas familias que produza un candidato van a `OUTSIDE_SCOPE`. A 6.8 dicía "ASSIGN salvo nun caso", o que contradicía a lista de seis familias. Retírase.

**Excluído da primeira PoC:** USES/DEFINES/ASSIGN como familias avaliadas (requiren expresións, e o golden sería caro de anotar); RECORD_LOCK_INTENT (L-SEM); SELECT, MONITOR e FOR como familias (só se seguen estruturalmente en dous casos); SQLRPGLE; RPG III; DBCS; ciclo con ficheiro primario.

---

## 5. Corpus proposto

### 5.1 Convencións

- **Clase de procedencia inicial:** todos os fragmentos son **ILL** (ilustrativos, non compilados). Despois da Fase 1 pasan a:
  - **CMP**: compilado sen erros;
  - **CMPW**: compilado con avisos;
  - **REJ**: rexeitado polo compilador;
  - **EXT**: compilación non completada por causas externas (obxecto que falta, autoridade…).
- **Perfil de compilación** (Proposta): **PC-1** = programa ILE con comando de creación vinculada, sen DEFINE, listing con expansión de copias, release actual. **PC-2** = PC-1 con DEFINE(X). Parámetros concretos: PV-LAB-CMD.
- **Fragmentos:** sintaxe orientativa. Cada un queda **pendente de confirmar** ata a súa compilación. Nos fragmentos fixed, as columnas exactas escríbense no ficheiro, non aquí.
- **"Esperado no compilador"** é unha **predición** (INF ou PV), non un resultado.

### 5.2 Bloque P — positivos (deben compilar)

| ID | Obxectivo | Fragmento (ILL) | Esperado compilador | Feitos esperados (familias da PoC) | Valida |
|---|---|---|---|---|---|
| P-01 | Free mínimo | `**FREE` / `dcl-s n int(10);` / `n = 1;` / `*inlr = *on;` | CMP (INF) | DECL.SYMBOL(n) | N2 (H-B), DECL |
| P-02 | Fixed mínimo con CHAIN e indicadores | F-spec DISK K entrada sobre PF de proba; C-spec `CHAIN` con 90 en 71–72; seguinte C-spec condicionada por 90 con `EXSR NOTFND`; BEGSR/ENDSR | CMP (INF) | IO_OPERATION(READ_BY_KEY); SETS_INDICATOR(90, RESULTING_NR); CONDITIONED_BY(FIXED, [(90,T)]); CALL_SITE(INTERNAL_SUBROUTINE) | Columnas (CD 7.1/7.2 vixencia INF); 13.3 |
| P-03 | Mixto limitado: fixed C + free con cols. 6–7 en branco | Unha C-spec EVAL fixed e unha liña free `x = 2;` | CMP (CD 7.4 Common Entries) | DECL | N2 |
| P-04 | IF/ELSEIF/ELSE en free | `if a=1; …; elseif a=2; …; else; …; endif;` | CMP | CONDITIONED_BY con chain_record de G-14 | GF-21 |
| P-05 | Cadea con dous ELSEIF | Como P-04 con p₂ | CMP | chain_record de G-15 e G-16 | GF-21 |
| P-06 | DOW | `dow n < 3; n += 1; enddo;` | CMP | CONDITIONED_BY(DOW_BODY) | GF-21 |
| P-07 | CALLP EXTPGM e EXTPROC | Dous prototipos e dúas chamadas | CMP (só compila; a vinculación de EXTPROC require un módulo; usar CRTRPGMOD para non vincular: PV-LAB-CMD) | CALL_SITE: mecanismo DYNAMIC vs BOUND | D-IR-21 |
| P-08 | CALL fixed con PLIST | `CALL 'PGMX'` + PLIST/PARM | CMP (compilación; a execución non se proba) | CALL_SITE(DYNAMIC, LITERAL) | D-IR-21 |
| P-09 | `/COPY` cualificada dun nivel | Principal free + copia con `dcl-s` | CMP; o listing mostra a expansión (PV) | INCLUDE_DIRECTIVE; DECL na instancia | GF-38 |
| P-10 | Mesma copia incluída dúas veces en ámbitos distintos (MAIN e dentro dun procedemento) | Copia con `dcl-s t int(10);` | CMP **se** a declaración local non choca coa global (PV) | Dous conxuntos de slots por InstancePos | G-18, GF-38 |
| P-11 | `/COPY` aniñada (2 niveis) | A → B → C | CMP | Cadea de instancias | 5.4, ρ 1:N |
| P-12 | Copia sen `**FREE` incluída desde `**FREE` | Principal `**FREE`; copia fixed (D-spec) | CMP (CD 7.4: as copias son fixed salvo `**FREE` na liña 1) | DECL na copia | N2, modo por copia |
| P-13 | `/IF DEFINED(X)` con PC-1 e PC-2 | Dúas ramas con `dcl-s` distintos | CMP nas dúas; o listing mostra ramas distintas (PV) | DECL só na rama activa | Vista condicional |
| P-14 | Chamada repetida nunha expresión | `x = f(a) + f(a);` | CMP (require f definida) | CALL_SITE(expresión) con OccurrenceSet de 2 | GF-19 |

### 5.3 Bloque N — negativos (deben ser rexeitados, ou non producir certos feitos)

| ID | Obxectivo | Fragmento (ILL) | Esperado compilador | Esperado ferramenta | Valida |
|---|---|---|---|---|---|
| N-01 | END en free | `if a=1; … end;` en `**FREE` | REJ (CD-R 7.5); 7.4: PV | TRANSITION_INVALID(END_IN_FREE); S11 INVALID; recovery_blocked | GF-30/41 (RS-69, RS-70) |
| N-02 | ENDIF sobrante | `endif;` sen IF | REJ (INF) | TRANSITION_INVALID; INVALID absorbente | RS-18 análogo |
| N-03 | Grupo partido en subrutina | IF aberto antes de ENDSR | REJ (CD 7.4: un grupo non se pode partir) | GROUP_SPLIT_AT_ENDSR | RS-28, RS-58 |
| N-04 | Opcode inexistente en fixed | C-spec cun opcode inventado | REJ (INF) | UnsupportedNode; S11/S6b UNCERTAIN | 9.4 |
| N-05 | `/FREE` en `**FREE` | `**FREE` + liña `/free` | REJ? (CD 7.4: "non se permite"; severidade PV) | INVALID_IN_FULLY_FREE | K5, PV-13 |
| N-06 | Directiva descoñecida entre instrucións | `/XYZ` | **Descoñecido** (PV-13) | UNRECOGNIZED_DIRECTIVE; L4 UNKNOWN ata o resultado | IR-70 |
| N-07 | `/TITLE` dentro dunha instrución de cálculo free | `x = y` / `/title + 5;` | CMP se se interpreta como división (CD 7.4); require variable TITLE declarada | RPG_TEXT; ningún INCLUDE nin directiva | IR-63, K3 |
| N-08 | Literal con `//` dentro | `s = 'a//b';` | CMP | Ningún comentario detectado dentro do literal | DEP-LEX-1 |

### 5.4 Bloque A — ambiguos e PV do compilador (o resultado do compilador decide)

| ID | Pregunta | Fragmento (ILL) | Esperado | Consecuencia segundo o resultado | PV |
|---|---|---|---|---|---|
| A-01 | END fixed pecha MONITOR? | C-spec MONITOR … ON-ERROR … END | **Descoñecido** | CMP → a táboa S11 pasa a "pecha" para ese release; REJ → "non pecha" | PV-02 |
| A-02 | END pecha FOR-EACH? FOR-EACH ten forma fixed? | Fixed e mixto | **Descoñecido**; require o PTF en 7.4 | Ídem | PV-02, PV-08 |
| A-03 | BEGSR dentro dunha subrutina aberta | BEGSR, BEGSR, ENDSR, ENDSR | **Descoñecido** (INF: rexeitado) | REJ → permite estudar GF-27 (BEGSR como áncora de S6b) | PV-03 |
| A-04 | `LIKE(y)` antes de declarar y | `dcl-s x like(y); dcl-s y int(10);` | **Descoñecido** (foro: permitido) | Pecha só a clase LIKE para ese release | PV-01 |
| A-05 | Subcampo dunha DS EXTNAME declarada despois | Referencia antes da DS | **Descoñecido** | Pecha só esa clase | PV-01 |
| A-06 | `DCL-DS` sen `END-DS` seguido de `DCL-PROC` | — | **Descoñecido** (INF: rexeitado) | Áncora DCL-PROC (GF-28) | PV-04 |
| A-07 | DS fixed seguida dunha D-spec standalone | Terminación implícita | CMP (INF) | Regra de terminación implícita para G-BOUND | PV-06 |

**Estes casos non avalían parsers nin a máquina de estados.** Quedan fóra da comparación inicial porque o seu comportamento correcto **aínda non está definido**: non hai golden posible ata coñecer a resposta do compilador. Usalos para avaliar parsers sería comparalos cunha predición nosa.

#### 5.4.1 Protocolo de observación dos casos A (6.8.1)

**Deseño en pares mínimos (Proposta).** Cada caso A ten:
- unha **variante de proba**, que contén o elemento examinado;
- unha **variante de control**, idéntica salvo nese elemento, que debe compilar (CMP).

Un REJ da variante de proba só se atribúe á hipótese se se cumpren **todas** estas condicións:
1. a variante de control é CMP no mesmo CompileRun-perfil;
2. a diferenza entre variantes está limitada ás liñas do elemento examinado (diff rexistrado);
3. a primeira mensaxe de diagnóstico de severidade de erro sinala unha posición dentro desas liñas, ou nas inmediatamente relacionadas (o peche correspondente), segundo o listing ou o job log;
4. non hai outras mensaxes de erro fóra desas liñas.

**Resultados posibles de cada caso A:**

| Resultado | Condición | Efecto en GOLD-FULL |
|---|---|---|
| `ACCEPTED` | Proba CMP ou CMPW e obxecto creado | A regra pasa a "admitido" **para ese release, PTF e perfil**. Rexístranse os avisos |
| `REJECTED_ATTRIBUTED` | Proba REJ, control CMP, condicións 1–4 | A regra pasa a "rexeitado" para ese release, PTF e perfil |
| `REJECTED_UNATTRIBUTED` | Proba REJ pero falla algunha condición | **Non resolve a hipótese.** Corríxese o fragmento e repítese |
| `INCONCLUSIVE` | EXT, control non CMP ou mensaxes contraditorias | Non resolve. Repítese ou documéntase o bloqueo |

**Evidencia que se conserva** (para proba e control): texto íntegro de mensaxes, con ID e severidade se están dispoñibles; posición informada; listing (se existe); existencia do obxecto e metadatos; diff entre variantes; xustificación escrita da atribución, revisada por unha segunda persoa.

**Detalle para A-03 (BEGSR dentro dunha subrutina aberta):**
- Proba: `BEGSR SR1` / `BEGSR SR2` / `ENDSR` / `ENDSR`.
- Control: `BEGSR SR1` / `ENDSR` / `BEGSR SR2` / `ENDSR`.
- Ambas variantes inclúen `EXSR` a cada subrutina, para que non haxa avisos de subrutina non usada que mesturen o diagnóstico (que existan eses avisos é PV).
- Observar se a mensaxe sinala o segundo BEGSR ou o primeiro ENDSR.
- **Con REJECTED_ATTRIBUTED:** a regra "BEGSR non pode aparecer dentro dunha subrutina aberta" queda observada. GF-27 só se pode reconsiderar despois, como decisión de deseño (BEGSR como áncora de S6b), cunha nova versión de GOLD-FULL.
- **Con ACCEPTED:** as subrutinas aniñadas son posibles e GF-27 segue sen recuperar S6b.

**Detalle para A-06 (`DCL-DS` sen `END-DS` seguido de `DCL-PROC`):**
- Proba: `dcl-ds d;` / `  f1 char(1);` / (sen `end-ds;`) / `dcl-proc p; … end-proc;`.
- Control: igual con `end-ds;`.
- Advertencia: unha DS sen peche pode xerar varias mensaxes encadeadas. A condición 4 probablemente falle. Se é así, o resultado é `REJECTED_UNATTRIBUTED` e debe dicirse, aínda que a hipótese pareza confirmada.
- Variante adicional (Proposta): DS cunha forma dunha liña sen `END-DS` (se existe para ese tipo de DS; PV) para separar "falta de peche" de "peche implícito por `DCL-PROC`".

**Incorporación a GOLD-FULL (antes de anotar):**
1. Para cada caso A resolto: nova versión de GOLD-FULL (v0.1.x) que muda o PV correspondente a "observado en release R, PTF P, perfil PC-n", cunha referencia ao CompileRun. A etiqueta CE aplícase **só** a esa observación.
2. As regras de deseño afectadas (GF-27, GF-28, GF-30, GF-32, táboa S11) revísanse nesa mesma versión. Seguen sendo decisións de deseño.
3. Os casos **non resoltos** (UNATTRIBUTED, INCONCLUSIVE) manteñen o PV. As construcións dependentes anótanse como GU ou NRT no golden.
4. Só despois desta versión se anota G-FACT das 27 unidades.

### 5.5 Bloque X — interacción

| ID | Combinación | Esperado compilador | Esperado ferramenta | Valida |
|---|---|---|---|---|
| X-01 | END en free dentro dun procedemento con BEGSR/ENDSR e `DCL-PROC` posteriores | REJ | RS-72, RS-73: S11 INVALID persistente; S6b con push/pop ordinario; ningunha recuperación | H-D |
| X-02 | Opcode inexistente dentro dun IF seguido de BEGSR (sen contradicións previas) | REJ (polo opcode) | RS-46: S11 recuperada en BEGSR, condicionada | 10.3 |
| X-03 | `/COPY` dentro dun bloque `/IF` inactivo con PC-1 | CMP | Copia non expandida; vista sen os seus feitos | Vista condicional |
| X-04 | Copia `**FREE` incluída nun fonte limitado e despois instrucións fixed no incluínte | CMP (CD 7.4: restáurase o modo) | Modo restaurado; IN-EXP con `**END-FREE` | PV-12 (H2) |
| X-05 | P-02 con unha liña de comentario `*` intercalada entre CHAIN e EXSR | CMP | Os mesmos feitos; SubjectLocator sen o comentario | H-C, trivia |

**Total: 14 P + 8 N + 7 A + 5 X = 34 unidades.**

| Conxunto | Unidades | Uso |
|---|---|---|
| Compiladas na Fase 1 | 34 (máis as variantes de control dos casos A e, se fai falta, dos N) | Oráculo |
| H0 (N2/N3 propios fronte a G-N2 e ao listing) | 34 | Avalía a nosa ferramenta, non os parsers |
| Avaliación de parsers e da máquina de estados (G-FACT, métricas) | **27** = 14 P + 8 N + 5 X | Fases 5–6 |
| Casos A | 7 | Só preguntas ao compilador (5.4.1); non se comparan parsers con eles na primeira rolda |

O tamaño xustifícase pola cobertura de hipóteses (asociación en 4.1), non por representatividade. As variantes de control **non** suman unidades avaliables.

### 5.6 Feitos en fontes rexeitados (REJ) — regra precisada

Un fonte rexeitado segue sendo útil para G-N2/G-BOUND e para comprobar abstencións. Para G-FACT aplícanse estas regras:

1. **Sen confirmación do compilador.** Un slot GP nun fonte REJ **nunca** se atribúe ao compilador. A súa procedencia é `ANNOTATION_ONLY`.
2. **Evidencia independente obrigatoria.** Un GP nun fonte REJ require, como mínimo, unha destas evidencias:
   - (a) a mesma rexión, idéntica byte a byte, compila nunha **variante de control** (par mínimo de 5.4.1);
   - (b) dúas anotadoras independentes coinciden, coa regra IBM citada (CD/CD-R) que xustifica a interpretación.

   Sen (a) nin (b), o slot non pode ser GP.
3. **Rexión afectada delimitada e xustificada.** Para cada fonte REJ, a anotación rexistra:
   - as posicións das mensaxes do compilador;
   - a rexión que a anotadora considera afectada e a regra que usa para delimitala (p. ex. "desde a apertura do grupo sen pechar ata o fin do procedemento");
   - por que se considera que esa rexión non contamina as demais.

   **Non hai regra universal:** a delimitación é por caso e queda xustificada por escrito.
4. **EXHAUSTIVE prohibido** en calquera contedor que solape a rexión afectada, **ou** que estea despois dela no mesmo ámbito, salvo que a evidencia (a) cubra ese contedor.
5. **Contaminación non delimitable:**
   - se a anotadora sabe que a verdade non se pode determinar co input → **GU**;
   - se non se sabe cal sería a saída correcta → **NRT**;
   - nunca GP nin GN.
6. Os slots de fontes REJ infórmanse **nun estrato separado** (`SOURCE_REJECTED`). Non se mesturan cos de fontes CMP nas métricas de decisión.

---

## 6. Protocolo de compilación e oráculo

### 6.1 Rexistro por compilación (CompileRun)

| Campo | Contido |
|---|---|
| CompileRunId | Identificador |
| Unidade | Biblioteca, ficheiro fonte, membro; UnitVersionId (hash dos bytes capturados segundo 6.3.1) |
| Copias | Para cada copia resolta: UnitId e UnitVersionId |
| CCSID | Do ficheiro fonte e do job; contexto de descodificación |
| Sistema | Release, inventario relevante de PTF, data e hora |
| Comando | Texto íntegro do comando executado e perfil (PC-1, PC-2) |
| Defines | Lista explícita |
| Library list e current library | No momento da compilación |
| Resultado | `CMP`, `CMPW`, `REJ`, `EXT` (6.2) |
| Mensaxes | IDs, severidade e texto, coa súa orixe (listing ou job log); hash |
| Listing | Texto íntegro e hash |
| Obxecto | Nome, tipo, timestamp e metadatos dispoñibles (para EVIDENCED) |

### 6.2 Clasificación do resultado

| Clase | Criterio (Proposta) | Uso |
|---|---|---|
| CMP | Obxecto creado, sen mensaxes por riba da severidade informativa | Oráculo de aceptación |
| CMPW | Obxecto creado, con avisos | Oráculo de aceptación; os avisos anótanse |
| REJ | Sen obxecto por erros **do fonte** (mensaxes de diagnóstico do compilador) | Oráculo de rexeitamento |
| EXT | Sen obxecto por causa externa (autoridade, obxecto que falta, recurso) | **Non é oráculo.** Repítese ou exclúese |
| MISMATCH_CONFIG | Compilado cunha configuración distinta da vista que analizamos | Non se usa como oráculo desa vista |

**Distinguir REJ de EXT** require ler as mensaxes. O criterio exacto (prefixos de ID, severidades) fíxase na Fase 0 coas mensaxes reais (PV-LAB-MSG). Mentres tanto, a clasificación faina unha persoa con xustificación rexistrada.

### 6.3 Que demostra e que non demostra o compilador

| Demostra (para ese release, PTF e configuración) | Non demostra |
|---|---|
| Aceptación ou rexeitamento do fonte | Que os nosos feitos sexan correctos |
| Mensaxes e posicións que informa | Que dous parsers que aceptan o mesmo coincidan na interpretación |
| A expansión de copias e ramas que mostre o listing | O comportamento en execución (chamadas efectivas, bloqueos, overrides) |
| Columnas e numeración de liñas do listing | Que outra configuración dea o mesmo resultado |
| A existencia do obxecto e os seus metadatos | Que un fonte rexeitado sexa "inválido" en sentido absoluto (pode faltar contexto) |

**Uso do listing como oráculo parcial (Proposta):** se o listing contén a expansión de copias, as liñas activas e as referencias cruzadas, serve de oráculo para G-N3 (vista) e para parte de DECL (nomes declarados). **Se o contén é PV** ata velo na Fase 0.

---

## 7. Protocolo de comparación de parsers

### 7.1 Candidatos da primeira rolda

Sen reinvestigación; só a comprobación de versión que se indica.

| Candidato | Pista | Comprobación na Fase 0 |
|---|---|---|
| JaRIKo (árbore ANTLR) | A (instrucións) | Versión exacta, hash do artefacto, acceso público á árbore e ás posicións (PV de 6.7.1) |
| rpgleparser | A | Versión de ANTLR e dependencias (PV de 6.7.1) |
| vscode-rpgle | B (só símbolos e referencias) | API do parser e versión |
| Parser propio mínimo | Control | — |
| Strumenta | A | **Só se hai licenza de avaliación local.** Se non, queda excluído como limitación comercial, non técnica |

### 7.2 Procedemento

1. **Entrada idéntica:** cada candidato recibe IN-ORIG (texto orixinal + resolvedor de copias, se o admite) e, nunha execución separada, IN-EXP.
2. **Illamento:** contedor fixado, sen rede, versión e hash do artefacto, tempo e memoria máximos iguais.
3. **Saídas conservadas sen normalizar:**
   - árbore nativa serializada;
   - diagnósticos nativos;
   - código de saída;
   - tempo.
   A normalización ao MSL faise noutra fase, cun adaptador versionado, e as dúas saídas consérvanse.
4. **Reproducibilidade:** cada candidato execútase **dúas veces** por unidade, e compáranse as **representacións de comparación** (7.2.1). Nunca se compara a saída en bruto directamente.

#### 7.2.1 Representación de comparación (6.8.1)

- A **saída nativa íntegra consérvase sempre** (con hash).
- Desde ela xérase unha **representación de comparación** mediante regras de normalización versionadas.
- Cada normalización rexistra: campo, valor orixinal, valor normalizado e ID e versión da regra. Nada se elimina sen deixar rexistro.

| Clase de campo | Regra (Proposta) |
|---|---|
| Timestamps e duracións | Substitúense por un marcador; o orixinal consérvase |
| Rutas absolutas | Pasan a relativas á raíz de entrada declarada |
| Identificadores internos de execución (hashes de obxectos, IDs de nodo do parser, enderezos) | Renumeración canónica por orde de percorrido da árbore |
| Orde de emisión de diagnósticos | Ordénanse por (posición, código, texto). **Antes** compróbase se a orde forma parte da semántica do parser (p. ex. un diagnóstico que depende doutro). Se si, non se reordena |
| Metadatos non semánticos (versión do runtime na cabeceira, host) | Separados da comparación, pero comparados aparte para detectar cambios de ambiente |
| Calquera campo non clasificado | **Compárase en bruto** |

**Clasificación das diferenzas entre as dúas execucións:**

| Clase | Condición | Resultado |
|---|---|---|
| Sen diferenza | Representacións idénticas | Reproducible |
| `REPRESENTATION_DIFF` | Só difiren campos normalizados | Reproducible; infórmase |
| `SEMANTIC_DIFF` | Difiren nodos, intervalos, tipos, diagnósticos (código ou posición) ou campos non clasificados | Candidato a `NONDETERMINISTIC`. Antes descártase un cambio de ambiente (comparando os metadatos separados). Se o ambiente é idéntico → `NONDETERMINISTIC` |
| `ENVIRONMENT_DIFF` | Os metadatos separados difiren | Non é un resultado do parser. Repítese en ambiente idéntico |

**Prohibición:** non se declara `NONDETERMINISTIC` por unha `REPRESENTATION_DIFF`. Tampouco se amplían as regras de normalización despois de ver os resultados sen versionar a regra e reexecutar todos os candidatos.

### 7.3 Que se compara (por candidato e por unidade, sen agregar inicialmente)

| Eixe | Medida |
|---|---|
| Aceptación | Acepta / rexeita / falla, comparado co oráculo do compilador. Unha táboa de confusión 2×2 por candidato, **sen porcentaxe**, sobre as 27 unidades avaliables |
| Erros sintácticos | Posición informada fronte á do compilador. Só se compara a liña; as columnas, se ambos as dan |
| Recuperación | Nos casos N e X: instrucións válidas posteriores ao erro que aparecen na árbore |
| Cobertura | Instrucións do subconxunto con nodo nativo mapeable |
| Coordenadas | Exactitude dos intervalos tras os mapas (H-C) |
| Fixed/free | Discrepancias de clasificación por rexistro, fronte a G-N2 e ao listing |
| Directivas | Tratamento nativo de `/COPY`, `/IF`, `/TITLE` en free (N-07) |
| Feitos | Métricas de GOLD-FULL (secc. 8) |
| Adaptador | Horas e liñas; nodos sen mapear |

**Regra:** dúas aceptacións non implican a mesma interpretación. A comparación de interpretacións faise sobre a árbore e os feitos, nunca sobre o código de saída.

---

## 8. Aplicación de GOLD-FULL

| Elemento | Aplicación na PoC | Limitación explícita |
|---|---|---|
| FSK, FOI, SubjectLocator | Completa | — |
| GP, GN, GU, NRT | Anotación con dobre revisión nas 27 unidades avaliables, despois de incorporar os resultados A | Fontes REJ segundo 5.6 (estrato `SOURCE_REJECTED`) |
| EXHAUSTIVE | Só en contedores pequenos e completamente anotados (P-01, P-04, P-06) | Non se marca en copias ata ter G-18 resolto |
| M_cons, M_any, TP, cotas | Completo, unha ComparisonRun por candidato e unha conxunta (G-19) | As cotas só se informan se N_UR > 0 |
| FactProduction e conflitos | Completo | Se o adaptador só emite unha produción por FOI, os conflitos non se exercitan: decláraselo |
| OccurrenceSet | Só P-14 | GF-19 segue PROVISIONAL; un caso non a valida |
| FactAttributes | Só chain_record (CONDITIONED_BY) e OccurrenceSet | Selectores fóra (USES/DEFINES non están) |
| HIT_CLEAN | Para as familias anteriores | — |
| SOURCE_VALIDITY | Casos CMP con obxecto e correspondencia demostrada → EVIDENCED **só se** a vista se reconstrúe co contexto de compilación rexistrado (PC-1/PC-2). Está baixo o noso control, así que é alcanzable no laboratorio | Isto **non** pecha PV-19 para obxectos do cliente: no laboratorio coñecemos o contexto porque o fixamos nós |
| STRUCTURE_CONTRADICTION_OBSERVED, recovery_blocked | N-01..N-04, X-01, X-02 | A atribución pódese comprobar no laboratorio comparando co oráculo (PV-17 parcial) |
| Resincronización | E-COND só se H0 falla nalgún caso; se non, inxéctanse diverxencias (RS-01..RS-12) nunha execución aparte | Inxectar diverxencias é un experimento sobre o arnés, non sobre o compilador |
| Coordenadas | SourcePos e InstancePos en todos os casos; H-COORD-1 con SBCS | DBCS fóra |

**Partes que quedan sen avaliar nesta PoC:** A-SLOT e C-POT (requiren adxudicacións reais en volume), as fichas USES/DEFINES/ASSIGN/RECORD_LOCK_INTENT, a contaminación L-SEM (só A-04/A-05 achegan datos de orde), e GF-27/GF-28 máis alá do que digan A-03 e A-06.

---

## 9. Experimentos sobre riscos coñecidos

| # | Risco | Experimento | Casos | Evidencia que se obtén |
|---|---|---|---|---|
| 1 | Clasificación fixed/free | G-N2 anotado e comparado co listing; os parsers fronte a G-N2 | P-01, P-03, P-12, X-04, N-05 | CE posible: interpretación do compilador nese release |
| 2 | END en free e bloqueo global | N-01, X-01: compilador + ferramenta | N-01, X-01 | CE posible do rexeitamento; o custo do bloqueo mídese como número de feitos abstidos fronte a feitos correctos perdidos (o golden indica cales serían correctos) |
| 3 | INVALID absorbente | X-01, N-02 | — | Coherencia do modelo cos datos; **non** é CE sobre IBM i |
| 4 | Resincronización S11/S6/S6b | Diverxencias inxectadas no arnés + A-03, A-06 | RS-01..12, A-03, A-06 | CE das regras do compilador que fundamentan as áncoras |
| 5 | ELSEIF e condicións | P-04, P-05 | — | Que os parsers distinguen as ramas; a semántica de ELSEIF é CD-R, non se proba en execución |
| 6 | Declaracións e ámbito | P-10, A-04, A-05 | — | CE da orde para LIKE e EXTNAME **só** nese release |
| 7 | Coordenadas | Todas as unidades: mapas B↔C↔K fronte ás columnas do listing | — | CE de H-COORD-1 no CCSID probado, se o listing expón columnas (PV) |
| 8 | `/COPY` repetida | P-10, P-11 | — | Coherencia de InstancePos; o listing mostra as dúas expansións (PV) |
| 9 | OccurrenceSet | P-14 | — | Un único caso: só comportamento dos parsers |
| 10 | Erros de extracción vs erros do parser | Cadea de atribución de 6.7.1 con árbores nativas gardadas | Todas | Distribución de erros por etapa; sen limiar |

---

## 10. Criterios de aceptación

### 10.1 Niveis e que se pode afirmar

| Nivel | Criterio (Proposta) | Que pasaría a CE |
|---|---|---|
| Regra individual do compilador (p. ex. END en free) | Mesmo resultado en **dúas** compilacións independentes do mesmo caso, en cada release probado | "En IBM i *x*.*y*, PTF *z*, configuración PC-n, o caso K produce o resultado R." **Nada máis** (nin outros releases nin variantes) |
| Familia de feitos para un parser | Golden con **0 slots en CONFLICTED_SLOT e 0 U** (N_UR = 0); métricas calculadas | CE do **comportamento dese parser** neste corpus. Ningunha afirmación de corrección xeral |
| Etapa da pipeline (H0) | 100 % dos rexistros do corpus clasificados e iguais a G-N2. O corpus é pequeno e construído para iso, polo que cada discrepancia se analiza individualmente | "A nosa N2 coincide coa interpretación do compilador, observada no listing, nestas 34 unidades" (só se o listing expón esa información) |
| Percorrido completo | H-A: dúas execucións idénticas | Reproducibilidade do arnés (CE sobre a nosa ferramenta, non sobre IBM i) |
| Parser | Táboas por eixe (7.3) **sen agregado único** | Selección provisional segundo 6.7 §8.2 **só despois** de rexustificar os limiares para un corpus de 27 casos (ver 10.2) |
| Modelo GOLD-FULL | Ningún resultado real queda sen etiqueta en 7.4; ningunha métrica indefinida inesperada; ningunha regra produciu un ESTABLISHED nunha rexión bloqueada | **Non hai CE para regras de deseño.** Só se pode marcar como "aplicada sen contradicións ao corpus X". Unha contradición obriga a revisar a regra |

### 10.2 Sobre os limiares

Os limiares de 6.7 §8.2 (≥ 90 % de cobertura, ≥ 95 % de posicións) **non se reutilizan** nesta PoC:
- con 27 casos, unha porcentaxe ten moita variabilidade e esconde que casos fallan;
- o corpus está deseñado para provocar fallos, non para ser representativo.

**Criterio cualitativo:** cada FP e cada FN nas familias da PoC debe ter unha **explicación atribuída** (etapa e causa). Un candidato descártase por fallos sistemáticos nunha categoría (p. ex. todas as columnas fixed desprazadas), non por unha porcentaxe. Os limiares numéricos defínense para a Fase 7, cun corpus máis amplo.

---

## 11. Fases de execución

| Fase | Obxectivo | Entradas | Procedemento | Resultados | Criterio de saída | Dependencias | Riscos | Decisións posibles |
|---|---|---|---|---|---|---|---|---|
| **0** Laboratorio | Confirmar acceso e capacidades | Sistema candidato | Comprobar release, PTF, permisos, comandos e parámetros (PV-LAB-CMD), extracción de spool e job log; compilar **un** programa trivial | Ficha do laboratorio | Compilación trivial con listing e mensaxes extraídos | Acceso | Sen acceso → todo bloqueado; permisos insuficientes | Escoller o sistema; fixar PC-1/PC-2 |
| **1** Corpus e oráculo | Escribir o corpus e compilalo | Secc. 5 | Escribir as 34 unidades e as variantes de control; compilar cada unha en PC-1 (e PC-2 onde aplique) dúas veces; clasificar CMP/CMPW/REJ/EXT | CompileRuns; clases de procedencia | Todo caso con clase non EXT, ou EXT explicado | 0 | Fragmentos que non compilan por erro noso (non polo que se quería probar) | Corrixir casos; resultados de A-01..A-07 → actualizar GOLD-FULL **antes** de anotar |
| **2** Captura e coordenadas | Validar 6.3.1 e H-COORD-1 | Membros do corpus | Capturar (P1–P10); calcular hashes; mapas B↔C↔K; comparar co listing | Informes de captura | Bytes idénticos entre métodos; mapas coherentes co listing (se o listing dá columnas) | 1 | O listing pode non expoñer columnas → H-COORD-1 só parcial | H-COORD-1 CE (SBCS, CCSID probado) ou segue PV |
| **3** Clasificación e estrutura | H0: N2, N3, G-BOUND, máquina de estados | Corpus + golden de etapa | Anotar G-N2, G-N3 e G-BOUND (dobre anotación); executar H0 | Informe H0 | Discrepancias explicadas | 2 | Desacordo entre anotadoras | Corrixir N2/N3 ou GOLD-FULL |
| **4** Extracción de feitos | Golden G-FACT e extractores comúns | MSL do parser de control | Anotar G-FACT; executar extractores sobre o parser de control | Feitos e métricas do control | Todo FP e FN atribuído | 3 | O custo de anotación | Axustar fichas (GF-18) |
| **5** Comparación | 7.2–7.3 | Candidatos | Executar IN-ORIG e IN-EXP, dúas veces cada un | Árbores, diagnósticos, adaptadores | Táboas por eixe completas | 4 | Licenzas, API non públicas | Descartar candidatos con fallos sistemáticos |
| **6** GOLD-FULL | Aplicar o modelo completo | Saídas de 5 | ComparisonRuns; M_cons/M_any; G-19 | Informe de métricas e incidencias do modelo | Criterio de 10.1, "Modelo" | 5 | Casos reais non contemplados | Revisión v0.2 de GOLD-FULL |
| **7** Ampliación | Cobertura | Resultados 1–6 | Engadir USES/DEFINES, outro release, máis casos | — | A definir con datos | 6 | — | Limiares numéricos |

**Cambio respecto da secuencia proposta:** os resultados de A-01..A-07 (Fase 1) resolven PV de GOLD-FULL que condicionan o golden. Por iso a anotación faise **despois** da Fase 1 e non antes.

---

## 12. Riscos e dependencias

| Risco | Efecto | Mitigación |
|---|---|---|
| Non hai laboratorio | PoC bloqueada; só se poden comparar parsers contra un golden sen oráculo (clase ILL) | Iniciar as Fases 3–5 en modo ILL, declarando que ningún resultado de compilador é CE |
| O sistema dispoñible ten un só release | Só se obteñen CE dese release | Declaralo; 7.4/7.5 por separado cando haxa acceso |
| O sistema público non permite certas operacións (spool, permisos) | Sen listing ou mensaxes | Comprobalo na Fase 0 |
| Fragmentos mal escritos | Rexeitamentos por erros alleos ao caso | Cada caso proba **unha** cousa; corrixir e recompilar |
| Sesgo do golden cara ao parser de control | Métricas inxustas | Anotación previa á execución dos parsers; dobre revisión |
| Licenza de Strumenta | Comparación incompleta | Declarar a exclusión como comercial |
| Custo de anotación | Atraso | Familias limitadas (secc. 4.2) |
| Interpretar a compilación como validación de feitos | Falsos CE | Regra 6.3 |

---

## 13. Decisións propostas

| ID | Decisión | Estado |
|---|---|---|
| D-EXP-01 | PoC thin slice de 34 unidades (27 avaliables + 7 A) con seis familias; ASSIGN só como sintaxe auxiliar | PROVISIONAL |
| D-EXP-09 | Casos A en pares mínimos con criterios de atribución (5.4.1) | ADOPT (método) |
| D-EXP-10 | GP en fontes REJ só con evidencia independente; estrato `SOURCE_REJECTED`; sen EXHAUSTIVE en rexións potencialmente contaminadas | ADOPT (método) |
| D-EXP-11 | Representación de comparación das saídas de parsers con normalización rexistrada (7.2.1) | ADOPT (método) |
| D-EXP-02 | Compilador antes que golden e parsers; resultados de A-xx incorporados a GOLD-FULL antes de anotar | ADOPT (Proposta de método) |
| D-EXP-03 | Clases de procedencia CMP/CMPW/REJ/EXT/MISMATCH_CONFIG | ADOPT; criterio exacto de REJ vs EXT PV-LAB-MSG |
| D-EXP-04 | Perfiles de compilación fixos e versionados (PC-1, PC-2) | ADOPT; parámetros PV-LAB-CMD |
| D-EXP-05 | Sen limiares porcentuais na primeira rolda; atribución obrigatoria de cada erro | ADOPT |
| D-EXP-06 | Ningunha regra de deseño pasa a CE; só comportamentos observados do compilador, dos parsers e da ferramenta | ADOPT |
| D-EXP-07 | Dúas execucións por candidato e unidade; NONDETERMINISTIC como resultado | ADOPT |
| D-EXP-08 | EVIDENCED usable no laboratorio porque o contexto de compilación é coñecido; isto non pecha PV-19 para o cliente | ADOPT |

---

## 14. Preguntas que necesitan información do laboratorio

1. Que sistema IBM i e que release (e PTF de compilador) estarán dispoñibles? Hai acceso a 7.4 e a 7.5?
2. Pódense crear bibliotecas, ficheiros fonte, PF e programas? Pódense ler os spool files e os job logs propios?
3. Que parámetros exactos ofrecen os comandos de compilación nese release para listing, expansión de copias, defines e vista de depuración? (PV-LAB-CMD)
4. Como distinguen as mensaxes os erros do fonte dos erros externos? (PV-LAB-MSG)
5. O listing contén columnas por liña, expansión de copias, liñas excluídas por `/IF` e referencias cruzadas? (determina o alcance de G-N3 e H-COORD-1)
6. Que CCSID teñen por defecto os ficheiros fonte e o job?
7. Os metadatos do obxecto permiten demostrar a correspondencia D1–D5 cos fontes do laboratorio? (alcance de EVIDENCED)
8. Está o PTF que habilita FOR-EACH no sistema 7.4, se existe?

---

## 15. Táboa final de etiquetas

| Afirmación | Etiqueta |
|---|---|
| Un grupo estruturado non pode partirse entre cálculos de subrutina (N-03) | CD 7.4 |
| As copias son fixed salvo `**FREE` na liña 1 e restáurase o modo (P-12, X-04) | CD 7.4 |
| Distinción fixed/free polas cols. 6–7 (P-03) | CD 7.4 |
| `/FREE` non permitido en `**FREE` (N-05) | CD 7.4; severidade PV |
| Barra + nome dentro de cálculo free (N-07) | CD 7.4 |
| END non aceptado en free (N-01) | CD-R 7.5; 7.4 PV |
| FOR-EACH en 7.4 require PTF | CD (What's New in 7.5); número PV |
| END con MONITOR/FOR-EACH; BEGSR aniñado; orde LIKE/EXTNAME; DCL-DS sen END-DS antes de DCL-PROC; terminación implícita de DS | PV (A-01..A-07) |
| Columnas da C-spec, CHAIN NR/ER | CD 7.1/7.2; vixencia INF |
| Comandos e parámetros de compilación e o seu efecto no listing | INF; PV-LAB-CMD |
| Contido do listing (columnas, expansión, ramas) | PV |
| H-COORD-1 | PV |
| Licenzas e repositorios dos candidatos | CD repositorio (6.7.1); Strumenta CD-F |
| Todo o deseño do protocolo, corpus, fases e criterios | Proposta |
| Calquera resultado experimental | **Ningún existe aínda** |

---

## 16. Próximo paso concreto

*(Actualizado na rev. T-01.)* A Fase 0 executouse con resultado PARTIAL (secc. 21). O próximo paso concreto está na secc. 25: capturar os bytes de T01 e obter o seu UnitVersionId, e despois recompilar T-01 co perfil PC-1 fixado.

GOLD-FULL v0.1.3 segue sendo **WORKING DOCUMENT — NOT VALIDATED**.

---

## 17. Auditoría de consistencia (6.8.1)

| Comprobación | Resultado |
|---|---|
| Sumas | 14 + 8 + 7 + 5 = 34; 14 + 8 + 5 = 27. Revisadas todas as cifras (secc. 1, 5.5, 7.3, 8, 10, 11, 13) |
| Hipóteses H-A..H-F con casos | Táboa de asociación en 4.1 |
| Cada caso ten resultado esperado e hipótese | P, N, X: columnas "Esperado" e "Valida". A: resultados posibles en 5.4.1 |
| Casos A non usados como evidencia para parsers | Excluídos das 27; incorporación previa á anotación (5.4.1) |
| Etiquetas | Mantidas; ningunha CE |
| Aceptación vs corrección | 6.3 e 5.6 (procedencia `ANNOTATION_ONLY`; estrato `SOURCE_REJECTED`) |
| ASSIGN | Só sintaxe auxiliar (4.2) |
| Permisos da Fase 0 | Non se presupoñen: a secc. 18 condiciona cada paso a unha autorización obtida no paso anterior |

---

## 18. Checklist operativa da Fase 0

Cada paso depende do anterior. **Ningún permiso se presupón:** o acceso para consultar fontes **non** implica permiso para crear obxectos nin compilar.

| # | Paso | Pregunta ou acción | Evidencia que se garda | Se falla |
|---|---|---|---|---|
| 1 | Identificar o sistema | Que IBM i está dispoñible? Quen é o propietario ou responsable? | Nome do sistema, responsable, data | BLOCKED |
| 2 | Natureza do sistema | É de desenvolvemento ou probas, ou alberga aplicacións reais (do cliente ou da empresa)? | Declaración escrita do responsable | Se alberga aplicacións reais e non hai autorización expresa para este uso → BLOCKED. **Non se propón compilar no sistema da aplicación real sen autorización expresa** |
| 3 | Autorización | Autorización expresa para crear fontes sintéticas, compilalas e crear obxectos | Autorización escrita (alcance, duración, persoa) | BLOCKED |
| 4 | Illamento e límites | Biblioteca illada propia; permisos concedidos; límites (sen tocar outras bibliotecas, sen executar programas salvo que se autorice, retirada ao final) | Nome da biblioteca, perfil de usuario, lista de permisos confirmados polo administrador | BLOCKED, ou PARTIAL se só falta algún permiso non esencial |
| 5 | Release e PTF | Obter release, nivel de PTF acumulativo e PTF do compilador RPG | Saída íntegra do método usado. **O método concrétase co administrador** (comando ou servizo SQL: PV-LAB-CMD) | PARTIAL (sen PTF non se poden interpretar os casos dependentes de PTF) |
| 6 | Comandos de compilación | Consultar a axuda ou o prompt dos comandos de compilación **no propio sistema** (parámetros de listing, expansión de copias, defines, vista de depuración, release de destino) | Captura da axuda e dos valores por defecto | PARTIAL se faltan parámetros de listing |
| 7 | Recuperar evidencias | Como se recuperan o job log, o spool do compilador (listing) e as mensaxes? Pódense exportar como texto sen perda? | Procedemento escrito; un exemplo de cada | PARTIAL se falta algunha |
| 8 | Programa trivial | Crear o ficheiro fonte e o membro (se está autorizado), cargar o programa T-01 (secc. 19) e compilalo | CompileRun completo (6.1) | Ver 18.1 |
| 9 | Conservar e decidir | Gardar todo fóra do sistema, con hashes; decidir PASS, PARTIAL ou BLOCKED | Informe da Fase 0 | — |

### 18.1 Criterios de resultado

| Resultado | Condición |
|---|---|
| **PASS** | Pasos 1–9 completos: autorización expresa; biblioteca illada; release e PTF obtidos; T-01 compilado con obxecto creado; listing, mensaxes e job log recuperados como texto; metadatos do obxecto e do sistema rexistrados; evidencia conservada con hashes |
| **PARTIAL** | Hai autorización e compílase T-01, pero falta algunha evidencia importante: listing non recuperable, PTF descoñecidos, mensaxes sen ID ou severidade, ou parámetros de listing non dispoñibles. **Hai que declarar que falta e que fases quedan limitadas:** sen listing non hai oráculo para G-N3 nin para H-COORD-1; sen PTF, os casos A dependentes de PTF non son interpretables |
| **BLOCKED** | Sen sistema, sen autorización expresa, sen biblioteca illada ou sen permiso para compilar |

**Non é PASS:** compilar en calquera biblioteca que non sexa a illada autorizada, ou sen evidencia conservada.

---

## 19. Programa trivial T-01

**Propósito:** comprobar a cadea creación do fonte → compilación → obxecto → mensaxes e listing → metadatos. **Non** proba ningunha regra RPG.

**Fonte proposto (ILL; sintaxe PV-LAB-SYNTAX ata compilalo):**

```
**FREE
dcl-s n int(10);
n = 1;
return;
```

**Xustificación da forma:**
- Usa `**FREE`, polo que non depende de columnas.
- Sen `/COPY`, SQL, ficheiros nin indicadores.
- `return;` evita usar `*INLR`. Que un procedemento principal de ciclo remate con RETURN sen LR é INF; o comportamento en execución non se proba, porque T-01 non se executa.
- Hai unha variable para que o listing teña polo menos unha entrada de referencia cruzada (se existe; PV).

**Membro e ficheiro (Proposta):** biblioteca illada `<LIBLAB>` (nome a fixar co administrador), ficheiro fonte `QRPGLESRC`, membro `T01`, tipo `RPGLE`. O CCSID do ficheiro fonte rexístrase; non se fixa aquí. Como se crea o ficheiro e se carga o membro (editor, RDi, Code for IBM i ou outro) decídese co administrador.

**Comando (forma orientativa, PV-LAB-CMD; non verificado para o release do laboratorio):**

```
CRTBNDRPG PGM(<LIBLAB>/T01) SRCFILE(<LIBLAB>/QRPGLESRC) SRCMBR(T01)
          OUTPUT(*PRINT) OPTION(<opcións de listing a confirmar>)
          DBGVIEW(<a confirmar>)
```

Antes de executalo hai que confirmar na axuda do sistema: nome do comando, parámetros, valores por defecto e efecto de cada un no listing (paso 6). Rexístrase o texto exacto executado.

**Evidencia mínima de T-01:** CompileRun (6.1) completo, en particular:
- comando íntegro;
- resultado (CMP, CMPW, REJ, EXT);
- mensaxes con ID e severidade;
- listing íntegro;
- obxecto creado e os seus metadatos;
- release e PTF;
- hash dos bytes do membro capturados segundo 6.3.1.

**Retirada (Proposta):** ao final da Fase 0, borrar ou conservar os obxectos segundo o que se acordase no paso 4.

---

## 20. Preguntas para o administrador do IBM i

1. Que sistema podemos usar? É de desenvolvemento ou probas, ou contén aplicacións reais? Quen autoriza o seu uso?
2. Podemos ter unha biblioteca illada propia? Con que nome e con que perfil de usuario?
3. Está permitido crear ficheiros fonte, membros e programas nesa biblioteca? E executar compilacións? Hai límites de recursos ou horarios?
4. Está permitido executar os programas compilados? (Na Fase 0 non é necesario; preguntámolo para fases posteriores.)
5. Que release e nivel de PTF ten o sistema? Pódenos facilitar a lista de PTF do compilador RPG, ou como consultala?
6. Que ferramentas usamos para editar e cargar fontes (editor do sistema, RDi, Code for IBM i)? Por que vía se conecta?
7. Como recuperamos o job log e o spool do compilador como texto? Hai restricións de acceso ao spool?
8. Que CCSID teñen por defecto o job e os ficheiros fonte novos?
9. Podemos crear un ficheiro físico mínimo (para os casos de E/S de fases posteriores)?
10. Que facemos cos obxectos ao rematar: borrámolos ou consérvanse? Durante canto tempo?
11. Hai outro sistema con outro release (7.4 ou 7.5) para repetir os experimentos?

---

## 21. Resultado da Fase 0 — primeira compilación real (T-01)

### 21.1 Identificación do laboratorio

| Dato | Valor | Fonte |
|---|---|---|
| Sistema | Máquina IBM i de probas, independente do sistema do cliente | Declaración da usuaria |
| Release | IBM i 7.4 | Declaración da usuaria; coherente coa cabeceira do listing (V7R4M0) |
| Permisos | Os necesarios para as operacións da PoC | Declaración da usuaria |
| Biblioteca | `SARTST` | Observado |
| Se `SARTST` contén só obxectos da PoC | **PV** (D-F1-04) | — |

### 21.2 Compilador

| Dato | Valor |
|---|---|
| Produto | `5770WDS V7R4M0` |
| Versión no listing | `5770WDS V7R4M0 190419` |
| PTF do compilador | **PV** (non recuperados) |

### 21.3 Identidade do fonte e do obxecto

| Concepto | Valor |
|---|---|
| UnitId | `SARTST/QRPGLESRC(T01)` |
| UnitVersionId da versión compilada en CR-20261123-001 | **Descoñecido.** Non se capturaron os bytes antes da compilación. Non se pode derivar do texto copiado na conversa (CCSID 284, lonxitude de rexistro e brancos finais descoñecidos). F1-01 calculará a identidade dos bytes capturados **agora**, que é outra cousa (21.11) |
| CCSID do ficheiro fonte | 284 (observado no listing) |
| Lonxitude de rexistro de `QRPGLESRC` | **PV** |
| Texto fonte declarado | `**FREE` / `dcl-s n int(10);` / `n = 1;` / `return;` (4 rexistros, coincide co reconto do listing) |
| Obxecto | `SARTST/T01` (*PGM), creado o 23/11/2026 ás 09:35:03 segundo o listing |
| CompileRunId | `CR-20261123-001` (Proposta de formato: `CR-AAAAMMDD-NNN`) |

### 21.4 Comando exacto (executado no laboratorio)

```cl
CRTBNDRPG PGM(SARTST/T01) SRCFILE(SARTST/QRPGLESRC) OPTION(*EVENTF) DBGVIEW(*SOURCE) TGTRLS(*CURRENT)
```

Non se especificou `SRCMBR`. O listing indica que o membro compilado foi `T01`.

### 21.5 Opcións efectivas observadas no listing

`*XREF *GEN *NOSECLVL *SHOWCPY *EXPDDS *EXT *NOSHOWSKP *NOSRCSTMT *DEBUGIO *UNREF *EVENTF`; DBGVIEW `*SOURCE`; TGTRLS `*CURRENT`; OUTPUT `*PRINT`.

- O comando só especificou `*EVENTF` en OPTION, pero o listing mostra once valores.
- **Non se afirma** que os outros dez sexan os valores por defecto do comando. Só se sabe que foron os efectivos nesta compilación. A procedencia de cada un (por defecto do comando, valor cambiado no sistema ou outra causa) é **PV**.
- Consecuencias para o protocolo (INF, secc. 22.4):
  - `*NOSHOWSKP` implica que o listing non mostrará as liñas omitidas por compilación condicional, que son necesarias para P-13 e X-03;
  - `*NOSECLVL` implica que non hai texto de segundo nivel das mensaxes, útil para atribuír os casos A e N.

### 21.6 Resultado

| Elemento | Valor observado |
|---|---|
| Clase | **CMP** (6.2): obxecto creado, gravidade máxima 00, 0 mensaxes no listing |
| Mensaxes no listing | Total 0; avisos 0; erros 0; erros graves 0 |
| Referencias cruzadas | Variable `N`: definida na liña 2, modificada na liña 3 |
| Ficheiros, indicadores, procedementos vinculados, importacións e exportacións | Ningún |
| Rexistros fonte / especificacións | 4 / 3 |
| Mensaxe final | "El programa T01 se ha situado en la biblioteca SARTST. La gravedad más alta es 00." |
| Mensaxe de ambiente | `CPD4090` (non se atopou o dispositivo de impresora PRT01; cola de saída cambiada a QGPL/QPRINT). **Clase: ambiente.** Non afectou ao listing nin ao obxecto e non se atribúe ao fonte. Non é unha mensaxe do compilador sobre o fonte |
| Listing | Recuperado, 7 páxinas |

### 21.7 Evidencias dispoñibles

- Listing completo (7 páxinas). **Pendente:** gardalo como texto íntegro con hash e rexistrar o método de recuperación e a identidade do spool file.
- Mensaxe final e CPD4090.
- Texto do comando.
- Existencia do obxecto (data e hora do listing).

### 21.8 Evidencias pendentes (non bloquean a Fase 1)

| Pendente | Por que non bloquea | Que limita |
|---|---|---|
| Job log completo da compilación | O listing e a mensaxe final xa dan o resultado e os diagnósticos do compilador | A orixe de mensaxes que só aparezan no job log (EXT vs REJ en casos raros) |
| Inventario de PTF de 5770WDS | O resto do corpus non depende de PTF | **A-02 (FOR-EACH en 7.4 require PTF):** un REJ será `INCONCLUSIVE` mentres non se coñezan os PTF; un ACCEPTED si é informativo |
| Identificador completo do job | Non é necesario para o resultado | Trazabilidade entre spool e job |
| Ligazón de CR-20261123-001 a bytes concretos | F1-01 dá a identidade da captura actual, non a da versión compilada (21.11) | CR-20261123-001 queda `UNLINKED` salvo evidencia retrospectiva (21.11) |
| Evento `*EVENTF` | — | Se a compilación xerou un ficheiro de eventos (INF: OPTION(*EVENTF) existe para iso; nome e localización PV), podería servir como fonte estruturada de mensaxes con posición. Comprobarase só se o listing non dá as posicións necesarias para os casos A |
| `SQL0418` nas consultas iniciais | Non se diagnostica aquí | Afecta ao método de captura proposto en F1-01, se usa SQL. Se falla, rexístrase e úsase unha alternativa (secc. 23) |

### 21.9 Clasificación

| Afirmación | Etiqueta |
|---|---|
| A compilación CR-20261123-001 de `SARTST/QRPGLESRC(T01)` co comando de 21.4, en IBM i 7.4 con 5770WDS V7R4M0, produciu un obxecto e gravidade máxima 00, cos datos de listing de 21.6 | **CE** (unha observación) |
| As opcións efectivas desa compilación foron as de 21.5 | **CE** (observadas no listing) |
| O listing contén referencias cruzadas e o resumo de mensaxes cando `*XREF` está activo | **CE** só para esta compilación |
| Repetir a compilación dá o mesmo resultado | **PV** |
| Influencia dos PTF | **PV** |
| Os valores de OPTION non especificados son os valores por defecto | **PV** |
| Os bytes compilados en CR-20261123-001 | **Descoñecidos**; a correspondencia coa captura actual só pode chegar a `RETROSPECTIVELY_CONSISTENT`, nunca a identidade demostrada (21.11) |
| Existencia e contido de OPTION(*EVENTF) como ficheiro de eventos | **INF / PV** |
| GOLD-FULL v0.1.3 | Sen cambios; **NOT VALIDATED** |

### 21.10 Límites do resultado

- **Demostra** que a cadea de compilación, listing e obxecto funciona no laboratorio e que o listing expón xref, opcións, CCSID e resumo de mensaxes.
- **Non demostra:**
  - nada sobre os 34 casos nin sobre ningunha regra RPG;
  - nada sobre parsers ou GOLD-FULL;
  - que o compilador sexa un oráculo de feitos (a xref dá definicións e modificacións de variables, que é unha observación parcial, non un golden);
  - a reproducibilidade.

### 21.11 Vinculación retrospectiva de T-01 (precisión B-7)

**Dúas identidades distintas que non se mesturan:**

| Identidade | Que identifica | Estado |
|---|---|---|
| `UnitVersionId(captura F1-01)` | Os bytes de `SARTST/QRPGLESRC(T01)` **no instante da captura de F1-01**, co método rexistrado | Pendente de F1-01 |
| Versión compilada en `CR-20261123-001` | Os bytes que o compilador leu ás 09:35:03 | **Descoñecida**: non houbo captura previa |

**Regra:** un hash obtido agora **non proba** que eses fosen os bytes compilados en CR-20261123-001. Entre a compilación e a captura o membro puido cambiar e, mesmo sen cambios, a igualdade non é observable directamente.

**Estado da ligazón compilación → versión (`compiled_version_link`; Proposta):**

| Estado | Condición |
|---|---|
| `ESTABLISHED_BY_PROTOCOL` | Captura inmediatamente antes da compilación e recaptura inmediatamente despois, co mesmo hash e sen cambios rexistrados no membro entre ambas. Só se pode aplicar a compilacións **futuras** (F1-02 en diante). É unha decisión de protocolo, non unha CE da identidade: queda un risco residual de cambio e reversión entre capturas |
| `RETROSPECTIVELY_CONSISTENT` | Evidencia posterior coherente coa captura actual, sen demostración (ver abaixo) |
| `UNLINKED` | Sen evidencia. **Estado actual de CR-20261123-001** |

**Evidencia que permitiría, como moito, `RETROSPECTIVELY_CONSISTENT` para CR-20261123-001:**
1. **Contido do listing.** As liñas fonte que mostra o listing coinciden co texto descodificado da captura actual. Comparación de **texto**, non de bytes (`CONTENT_MATCHED_UNDER_POLICY` de 6.3.1).
2. **Metadatos de cambio do membro.** Se se pode obter a data e hora do último cambio do membro e esta é **anterior** a 09:35:03 do 23/11/2026, é coherente con que non houbo cambios despois. Mecanismo e fiabilidade: PV.
3. **Metadatos de fonte no obxecto.** Se o obxecto `SARTST/T01` rexistra información do fonte e da súa data de cambio (6.3; columnas concretas PV), compárase coa evidencia anterior.

Con DBGVIEW(*SOURCE) o obxecto **non** garda unha copia do fonte (INF; con `*LIST` gardaría unha vista de listing). Polo tanto **non hai ningunha vía para demostrar a identidade de bytes** de CR-20261123-001.

**Consecuencia práctica:** CR-20261123-001 conserva o seu valor como CE da cadea de compilación (21.9), pero non se usa como evidencia ligada a unha versión. F1-02 (recompilación de T-01 con PC-1) é a primeira compilación que pode quedar `ESTABLISHED_BY_PROTOCOL`.

**Estado da Fase 0 segundo 18.1: PARTIAL.** Falta o inventario de PTF, o job log e o hash dos bytes. A usuaria decide continuar: os pendentes non bloquean a Fase 1, pero limitan A-02 e quedan rexistrados.

---

## 22. Preparación da Fase 1

### 22.1 Identidades

| Identidade | Definición | Exemplo |
|---|---|---|
| UnitId | Enderezo lóxico do membro: `SARTST/<ficheiro>(<membro>)` | `SARTST/QRPGLESRC(P01)` |
| UnitVersionId | H-SOURCE-BYTES (6.3.1) dos bytes **capturados do membro** despois de transferilo e antes de compilalo, co método de captura rexistrado | Pendente en todos |
| CompileRunId | Unha compilación concreta dunha UnitVersionId cun perfil | `CR-20261123-002`… |

**Engadido B-10:**

| Identidade | Engadido |
|---|---|
| `SourceCapture` (CaptureId) | Evento de captura: UnitId, método e versión, ferramenta, data e hora, CCSID do job, resultado. Unha captura produce **unha** UnitVersionId. Dúas capturas dos mesmos bytes dan dous CaptureId e a mesma UnitVersionId |
| `compiled_version_link` | Ligazón CompileRunId → UnitVersionId, co estado de 21.11 |

**Regras:**
- Cada membro (unidade, copia, control ou variante) ten o seu **propio UnitId**.
- Un mesmo UnitId pode ter **varias UnitVersionId** ao longo do tempo (p. ex. corrección dun fonte, paso 6 de 24.3). Cada corrección crea unha UnitVersionId nova; nunca se reutiliza.
- **Cada compilación ten o seu CompileRunId**, mesmo unha repetición idéntica (paso 9). Dúas repeticións comparten UnitVersionId e perfil, pero teñen CompileRunId distintos.
- **Controis e variantes:** teñen UnitId, UnitVersionId e CompileRunId propios. O par proba/control rexístrase como relación explícita `CONTROL_OF(UnitId control → UnitId proba, caso A-nn ou N-nn)`. A atribución de 5.4.1 cita **os dous CompileRunId e as dúas UnitVersionId** comparadas, non só os nomes dos membros.
- **O ficheiro local de VS Code non é a UnitVersionId.** A transferencia converte de UTF-8 a CCSID 284 (INF). O que se identifica son os bytes do membro.

**Dependencias que debe referenciar cada CompileRun:**

| Dependencia | Identidade que se rexistra | Cando se captura |
|---|---|---|
| Fonte principal | UnitVersionId + `compiled_version_link` | Antes e despois da compilación (21.11) |
| Copias resoltas (`/COPY`, `/INCLUDE`, aniñadas) | Para cada instancia: localizador da directiva, UnitId resolto, **UnitVersionId capturada antes da compilación** | Xunto co fonte principal. Unha copia sen captura deixa o CompileRun en `DEPENDENCY_UNLINKED` |
| Descricións externas (PF usados por F-spec ou EXTNAME) | Obxecto PF (biblioteca e nome), identificador de nivel do formato se é observable (PV), e UnitVersionId do membro DDS desde o que se creou | Antes da compilación |
| Módulos ou programas de servizo vinculados | Obxecto e data de creación; non hai bytes fonte | Se aplica (P-07, P-10, P-14) |
| Defines e perfil | Perfil (PC-1, PC-2, PC-1b) e comando íntegro | Sempre |
| Contorno | Release, PTF coñecidos, CCSID do job, library list se é relevante | Sempre (os PTF poden constar como "descoñecidos") |

Un CompileRun só se considera **completamente ligado** se todas as súas dependencias de fonte (principal e copias) están `ESTABLISHED_BY_PROTOCOL`. Se non, estado `PARTIALLY_LINKED`, cos detalles por dependencia.

### 22.1.1 Semántica da captura por `HEX(SRCDTA)` (precisión B-8)

**Obxectivo da captura:** os bytes do campo `SRCDTA` de cada rexistro do membro, tal como están almacenados, en orde de rexistro. Isto é **R1 / H-SOURCE-BYTES** de 6.3.1.

**Tres representacións que non se deben confundir:**

| Representación | Contido | Relación coa consulta |
|---|---|---|
| Bytes de `SRCDTA` (R1) | A secuencia de bytes do campo de datos de cada rexistro, de lonxitude fixa, incluídos os brancos finais | É o que se quere obter |
| Representación hexadecimal | Texto con dous díxitos hexadecimais por byte, que devolve `HEX(SRCDTA)` como cadea de caracteres | É o que devolve a consulta. Os díxitos son texto no CCSID da sesión cliente (INF); os bytes recupéranse descodificando os pares hexadecimais localmente |
| Imaxe completa do rexistro (R0, H-RECORD-IMAGE) | Todos os bytes do rexistro: `SRCSEQ`, `SRCDAT` e `SRCDTA` na súa representación almacenada | **Non** a dá esta consulta: `SRCSEQ` e `SRCDAT` chegan como valores numéricos, non como os seus bytes almacenados. Este método non permite calcular H-RECORD-IMAGE |

**Que se supón e que hai que probar (todo PV):**

| ID | Propiedade | Por que importa |
|---|---|---|
| C-1 | `HEX(SRCDTA)` devolve os bytes almacenados no CCSID do campo (284), **sen conversión** previa ao CCSID do job ou do cliente | Se houbese conversión, o hash identificaría unha transformación e non os bytes |
| C-2 | Cada valor ten exactamente `2 × lonxitude do campo` díxitos (brancos finais conservados) | Se se recortan os brancos, os hashes non son comparables |
| C-3 | O alias selecciona o membro indicado e non outro (6.3: o SQL ordinario le o primeiro membro) | Identidade da unidade |
| C-4 | A orde por número de rexistro relativo reproduce a orde ordinal dos rexistros da captura | 6.3.1 distingue ordinal e RRN; nun membro sen borrados deberían coincidir (INF) |
| C-5 | Dúas capturas sucesivas sen cambios dan o mesmo hash | Reproducibilidade do método |

**Condicións para aceptar o método como base de UnitVersionId (Proposta):**
1. C-5 compróbase en F1-01 (dúas capturas).
2. C-2 compróbase en F1-01 (lonxitudes).
3. C-3 compróbase en F1-01 contrastando o número de rexistros cunha fonte independente da consulta (D-F1-09).
4. C-1 e C-4 **non** se poden comprobar só con T01, porque T01 só contén caracteres comúns. Requiren unha proba con bytes coñecidos (D-F1-10): un membro de validación con caracteres cuxa codificación difire entre CCSID 284 e outros CCSID, contrastado cun segundo método independente. **Ese membro non forma parte do corpus.**
5. Mentres C-1 e C-4 non se comproben, as UnitVersionId obtidas levan o estado `CAPTURE_METHOD_UNVALIDATED`. Úsanse para ligar compilacións (21.11), pero non se presentan como bytes físicos demostrados.

Ningunha destas propiedades é CE ata executar a proba correspondente.

### 22.2 Convención de nomes de membro (Proposta)

- Unidades: `P01..P14`, `N01..N08`, `X01..X05`.
- Casos A: `A01T` (proba) e `A01C` (control) … `A07T`/`A07C`, máis `A06V` (variante adicional de 5.4.1).
- Controles de N e X: sufixo `C` (`N01C`…).
- Copias: `C09`, `C10`, `C11A`, `C11B`, `C12`, `CX03`, `CX04`.
- Ficheiros físicos de proba: en `SARTST/QDDSSRC`, membros `PFTST` e `PFEXT` (**DDS pendente de redactar**, secc. 22.3).

Todos os nomes teñen ≤ 10 caracteres.

### 22.3 Estado dos fontes

O documento define, para a maioría dos casos, **esbozos** (secc. 5), non fontes completos. Isto non se inventa aquí. Estado por unidade:

| Estado | Significado |
|---|---|
| `TXT` | O texto completo está no documento (só P-01 e T-01) |
| `ESB` | Esbozo: hai que redactar o texto completo (columnas fixed, declaracións auxiliares) antes de transferir. Revisión por dúas persoas |
| `ESB+DEP` | Esbozo e, ademais, depende doutro artefacto que non está definido (PF, procedemento, copia) |

**Inconsistencia detectada no corpus (non se corrixe sen decisión):** a selección de funcionalidades (4.2) inclúe READ, pero ningún caso P/N/X contén READ. Opcións: (a) engadir READ a P-02 como segunda operación; (b) retiralo de 4.2. Decisión D-F1-07.

### 22.4 Perfil de compilación PC-1 (Proposta, pendente de execución; precisión B-9)

**Tres capas que non se mesturan:**
- **Observado (CE):** o que mostrou o listing de CR-20261123-001.
- **Decidido (Proposta):** o que o protocolo especificará explicitamente en PC-1.
- **PV-LAB-CMD:** se o compilador acepta cada valor e se se comporta como esperamos.

**Clase de efecto (INF; PV ata comprobalo):**
- `COMP`: afecta á compilación ou ao obxecto xerado;
- `LIST`: só afecta á presentación do listing;
- `ART`: xera outro artefacto.

| Parámetro / valor | Observado en T-01 (CE) | Decidido en PC-1 (Proposta) | Efecto (INF) | Pendente (PV-LAB-CMD) |
|---|---|---|---|---|
| OPTION `*XREF` | Si | Especificar | LIST (referencias cruzadas) | Comportamento: — (observado) |
| OPTION `*GEN` | Si | Especificar | COMP (xera obxecto) | — |
| OPTION `*NOSECLVL` → `*SECLVL` | `*NOSECLVL` | **Cambiar a `*SECLVL`** | LIST (texto de segundo nivel das mensaxes) | Aceptación do valor `*SECLVL`; que non altere o obxecto |
| OPTION `*SHOWCPY` | Si | Especificar | LIST (mostra as copias no listing; a expansión prodúcese igual) | Contido real cando hai copias (P-09) |
| OPTION `*EXPDDS` | Si | Especificar | LIST (descricións externas expandidas) | Contido real con PF (P-02) |
| OPTION `*EXT` | Si | Especificar | LIST (sección de referencias externas) | — |
| OPTION `*NOSHOWSKP` → `*SHOWSKP` | `*NOSHOWSKP` | **Cambiar a `*SHOWSKP`** | LIST (liñas omitidas por `/IF`) | Aceptación do valor; contido real (P-13) |
| OPTION `*NOSRCSTMT` | Si | Especificar (sen cambio) | Mixto: numeración de instrucións no listing e, posiblemente, nos datos de depuración (INF) | — |
| OPTION `*DEBUGIO` | Si | Especificar | COMP (datos de depuración para operacións de E/S) | — |
| OPTION `*UNREF` | Si | Especificar | COMP (inclusión de campos non referenciados) | — |
| OPTION `*EVENTF` | Si (especificado no comando) | Especificar | ART (ficheiro de eventos) | Nome e localización do artefacto |
| DBGVIEW `*SOURCE` | Si | Especificar | COMP (datos de depuración; non garda copia do fonte, INF) | — |
| TGTRLS `*CURRENT` | Si | Especificar | COMP | — |
| OUTPUT `*PRINT` | Si (no listing) | Especificar | LIST (xera o listing) | — |
| SRCMBR | Non especificado | **Especificar sempre** | Selección do fonte | — |
| Defines (PC-2) | Non observado | Engadir `X` en PC-2 | COMP (ramas activas) | Nome do parámetro e sintaxe |

**Consecuencia:** os dous únicos cambios respecto de T-01 (`*SECLVL`, `*SHOWSKP`) son de clase LIST. Polo tanto, espérase (INF) que PC-1 non cambie o obxecto respecto do perfil de T-01, só o listing. Non se presenta como CE.

- **Comando para P-07:** módulo sen vincular (CRTRPGMOD; PV-LAB-CMD).
- **P-10 e P-14** conteñen subprocedementos. Se CRTBNDRPG os rexeita co grupo de activación por defecto, as mensaxes indicarano. Nese caso engádese a opción necesaria e rexístrase como perfil PC-1b (**INF, non verificado**).

### 22.5 Que pode achegar o compilador (oráculo), con este laboratorio

| Información | Observable? | Estado |
|---|---|---|
| Aceptación ou rexeitamento; gravidade máxima | Si (listing e mensaxe final) | CE en T-01 |
| Mensaxes con ID, severidade e posición | Resumo no listing: si. IDs e posicións individuais: só observados os de ambiente (CPD4090); as mensaxes do compilador por liña aínda non se viron, porque T-01 non tiña ningunha | **PV** ata o primeiro caso con erros |
| Referencias cruzadas (variables: definición e modificación) | Si | CE en T-01 |
| Referencias a ficheiros, indicadores e procedementos | Seccións presentes (baleiras en T-01) | Contido real PV |
| Expansión de copias (`*SHOWCPY`) | Opción activa en T-01, sen copias para comprobalo | PV ata P-09 |
| Liñas omitidas por `/IF` (`*SHOWSKP`) | Desactivado en T-01 | PV ata PC-1 |
| Columnas por liña (H-COORD-1) | Non comprobado | PV |
| Estrutura (aniñamento IF/DO) | Non hai evidencia de que o listing a mostre | **Non demostrado** |
| Clasificación fixed/free por rexistro | Non hai evidencia directa no listing | **Non demostrado**; só indirecta (aceptación e diagnósticos) |
| Feitos de GOLD-FULL | Non | O compilador **non** é oráculo de feitos; a xref é unha observación parcial de DECL |

---

## 23. Matriz operativa dos 34 casos

**Columnas:** Membros (UnitId = `SARTST/QRPGLESRC(membro)`; UnitVersionId pendente en todos), Hipótese, Familias, Esperado (predición, non resultado), Dependencias, Control, Evidencia, Estado do fonte.

**Evidencia:** L = listing; M = mensaxes con ID, severidade e posición; O = obxecto; X = xref; S = expansión de copias; K = liñas omitidas (`*SHOWSKP`); J = job log se está dispoñible.

**Criterio de clasificación:** P/N/X → CMP / CMPW / REJ / EXT / MISMATCH_CONFIG (6.2). Nos N e X con control: REJ atribuído só cos criterios de 5.4.1. A → ACCEPTED / REJECTED_ATTRIBUTED / REJECTED_UNATTRIBUTED / INCONCLUSIVE (5.4.1).

| ID | Membros | Grupo | Hipótese | Familias | Esperado | Dependencias | Control | Evidencia | Fonte |
|---|---|---|---|---|---|---|---|---|---|
| P-01 | P01 | P | H-B, H-A | DECL | CMP | — | Non | L,M,O,X | TXT |
| P-02 | P02 | P | H-B, H-C | IO, SETS_IND, COND, CALL_SITE | CMP | PF `PFTST` (DDS pendente) | Non | L,M,O,X | ESB+DEP |
| P-03 | P03 | P | H-B | DECL | CMP | — | Non | L,M,O,X | ESB |
| P-04 | P04 | P | GF-21 | COND | CMP | — | Non | L,M,O | ESB |
| P-05 | P05 | P | GF-21 | COND | CMP | — | Non | L,M,O | ESB |
| P-06 | P06 | P | GF-21 | COND | CMP | — | Non | L,M,O | ESB |
| P-07 | P07 | P | D-IR-21 | CALL_SITE | CMP como *MODULE | Comando de módulo (PV-LAB-CMD) | Non | L,M,O | ESB |
| P-08 | P08 | P | D-IR-21 | CALL_SITE | CMP (PGMX non ten que existir: INF) | — | Non | L,M,O,X | ESB |
| P-09 | P09, C09 | P | GF-38 | INCLUDE, DECL | CMP; expansión visible | Copia C09 | Non | L,M,O,S | ESB+DEP |
| P-10 | P10, C10 | P | G-18, GF-38 | DECL, INCLUDE | CMP se non hai conflito (PV) | C10; subprocedemento (PC-1b?) | Non | L,M,O,S,X | ESB+DEP |
| P-11 | P11, C11A, C11B | P | ρ 1:N | INCLUDE | CMP | Copias aniñadas | Non | L,M,O,S | ESB+DEP |
| P-12 | P12, C12 | P | Modo por copia | DECL | CMP (CD 7.4) | C12 fixed | Non | L,M,O,S | ESB+DEP |
| P-13 | P13 | P | Vista condicional | DECL | CMP en PC-1 e PC-2; ramas distintas | PC-2; `*SHOWSKP` | Non (PC-1 e PC-2 contrastan entre si) | L,M,O,K,X | ESB |
| P-14 | P14 | P | GF-19 | CALL_SITE | CMP | Procedemento f (PC-1b?) | Non | L,M,O,X | ESB+DEP |
| N-01 | N01, N01C | N | GF-30/41 (H-D, H-F) | Estrutura | REJ (CD-R 7.5; 7.4 PV) | — | Si | L,M,O | ESB |
| N-02 | N02, N02C | N | H-D | Estrutura | REJ (INF) | — | Si | L,M,O | ESB |
| N-03 | N03, N03C | N | CD 7.4 (H-D) | Estrutura | REJ | — | Si | L,M,O | ESB |
| N-04 | N04, N04C | N | 9.4 (H-D) | Estrutura | REJ (INF) | — | Si | L,M,O | ESB |
| N-05 | N05, N05C | N | K5 (H-B, H-F) | Directivas | REJ? (severidade PV) | — | Si | L,M,O | ESB |
| N-06 | N06, N06C | N | IR-70 (H-F) | Directivas | Descoñecido | — | Si | L,M,O | ESB |
| N-07 | N07 | N | K3 (H-B) | — (ningún INCLUDE) | CMP | Variable TITLE declarada | Non | L,M,O,X | ESB |
| N-08 | N08 | N | DEP-LEX-1 (H-B) | — | CMP | — | Non | L,M,O | ESB |
| A-01 | A01T, A01C | A | PV-02 | — | Descoñecido | — | Si | L,M,O,J | ESB |
| A-02 | A02T, A02C | A | PV-02, PV-08 | — | Descoñecido | **PTF de FOR-EACH descoñecidos:** un REJ será INCONCLUSIVE | Si | L,M,O,J | ESB |
| A-03 | A03T, A03C | A | PV-03 | — | Descoñecido (INF: REJ) | EXSR a ambas subrutinas | Si | L,M,O,J | ESB |
| A-04 | A04T, A04C | A | PV-01 (LIKE) | — | Descoñecido | — | Si | L,M,O,X,J | ESB |
| A-05 | A05T, A05C | A | PV-01 (EXTNAME) | — | Descoñecido | PF `PFEXT` (DDS pendente) | Si | L,M,O,X,J | ESB+DEP |
| A-06 | A06T, A06C, A06V | A | PV-04 | — | Descoñecido (INF: REJ en cascada) | — | Si (+ variante) | L,M,O,J | ESB |
| A-07 | A07T, A07C | A | PV-06 | — | CMP (INF) | — | Si | L,M,O,X,J | ESB |
| X-01 | X01, X01C | X | H-D | Estrutura | REJ | — | Recomendable | L,M,O | ESB |
| X-02 | X02, X02C | X | H-D | Estrutura | REJ (opcode) | — | Recomendable | L,M,O | ESB |
| X-03 | X03, CX03 | X | Vista condicional | INCLUDE | CMP; copia non expandida | `*SHOWSKP`; CX03 | Non | L,M,O,S,K | ESB+DEP |
| X-04 | X04, CX04 | X | PV-12 (H2) | DECL | CMP (CD 7.4) | CX04 `**FREE` | Non | L,M,O,S | ESB+DEP |
| X-05 | X05 | X | H-C, trivia | Como P-02 | CMP | PF `PFTST` | Non | L,M,O,X | ESB+DEP |

**Recontos:**
- 34 unidades;
- 7 copias;
- 2 PF;
- 16 controles e variantes: A01C–A07C (7) + A06V (1) + N01C–N06C (6) + X01C–X02C (2) = **16**;
- total de membros = 34 + 7 + 16 = **57**, máis 2 membros DDS.

---

## 24. Plan da Fase 1

### 24.1 Ferramentas: que fai cada unha

| Ferramenta | Uso na Fase 1 |
|---|---|
| **VS Code + extensión de IBM i que xa se usa** | Editar o corpus localmente e transferir os membros (a extensión converte de UTF-8 ao CCSID do ficheiro: INF). Opcionalmente, executar comandos e ver o spool, se a extensión o permite no laboratorio |
| **ACS (Run SQL Scripts)** | Consultas SQL de captura de bytes (F1-01) e metadatos |
| **Emulador 5250** | Comandos CL interactivos, spool e job log |

**Regra:** rexistrar sempre con que ferramenta se fixo cada operación. A mesma acción feita con ferramentas distintas pode producir bytes distintos (conversión de CCSID).

### 24.2 Estado da sintaxe dos comandos

| Comando | Estado |
|---|---|
| `CRTBNDRPG PGM(SARTST/T01) SRCFILE(SARTST/QRPGLESRC) OPTION(*EVENTF) DBGVIEW(*SOURCE) TGTRLS(*CURRENT)` | **Executado con éxito no laboratorio** (CR-20261123-001) |
| CRTBNDRPG coa lista OPTION de PC-1, e `SRCMBR(...)` | Orientativo; PV-LAB-CMD |
| Comando de módulo (P-07), creación de PF desde DDS, creación de ficheiro fonte DDS | Orientativo; PV-LAB-CMD |
| Alias SQL e consulta HEX de F1-01 | Orientativo; PV (e posible relación con SQL0418) |

### 24.3 Pasos

| # | Paso | Detalle | Saída |
|---|---|---|---|
| 1 | **Corpus local** | Cartafol local cunha subcarpeta por grupo (P, N, A, X, COPY, DDS). Un ficheiro por membro, co nome do membro. Cabeceira de metadatos **fóra** do fonte (ficheiro paralelo): ID, grupo, hipótese, autoría e revisión. Redactar os textos completos (ESB → texto) e facer a revisión dobre | Corpus versionado localmente (aínda sen repositorio definitivo: carpeta con control de versións local) |
| 2 | **Organización no IBM i** | Decidir se se usa `SARTST` ou unha biblioteca nova só para a PoC (D-F1-04). Ficheiros: `QRPGLESRC` (unidades, controles, copias) e `QDDSSRC` (PF). Comprobar a lonxitude de rexistro de `QRPGLESRC`: os fixed necesitan 80 columnas de datos (D-F1-02) | Estrutura confirmada |
| 3 | **Limitación de caracteres** | Evitar no corpus caracteres con correspondencia variable en EBCDIC 284 (p. ex. `[ ] ! \| # @`) salvo que un caso o probe deliberadamente (INF) | Lista de comprobación |
| 4 | **Transferencia** | Membro a membro co mesmo método, rexistrando o método. **Despois** de cada transferencia, capturar os bytes (F1-01) para obter a UnitVersionId | UnitVersionId por membro |
| 5 | **Orde de compilación** | (a) T-01 con PC-1 (valida o perfil). (b) P-01, P-03..P-06, N-07, N-08 (sen dependencias). (c) PF e despois P-02 e X-05. (d) Copias e P-09, P-11, P-12, X-04. (e) P-13 e X-03 (PC-1 e PC-2). (f) P-07, P-08, P-10, P-14. (g) N-01..N-06: **primeiro cada control, despois a proba**. (h) X-01, X-02 (control primeiro). (i) A-01..A-07: control primeiro; A-02 ao final | Un CompileRun por compilación |
| 6 | **Fontes que non compilan** | Se un caso que se prevía CMP dá REJ: non se modifica a predición. Analízanse as mensaxes. Se o erro é alleo ao que o caso quería probar → corríxese o fonte (nova UnitVersionId, motivo rexistrado) e recompílase. Se non → o REJ é un resultado. Nos casos con control: se o control non é CMP, corríxese o control antes de interpretar a proba | Rexistro de correccións |
| 7 | **Recuperación de evidencias** | Por compilación: listing íntegro como texto (método e identidade do spool rexistrados), mensaxe final, obxecto (si/non, data e hora). Job log **cando estea dispoñible, sen bloquear** | Ficheiros de evidencia con hash |
| 8 | **Rexistro** | Unha fila por CompileRun: CompileRunId, UnitId, UnitVersionId e `compiled_version_link`, dependencias segundo 22.1 (copias, PF, módulos, cada unha coa súa identidade), relación `CONTROL_OF` se aplica, perfil, comando íntegro, opcións do listing, release, PTF coñecidos (de momento "descoñecidos"), CCSID, clase do resultado, gravidade máxima, recontos de mensaxes, hash do listing, obxecto, observacións | Táboa de resultados (pode ser un Sheet ou un CSV local) |
| 9 | **Repetición** | Cada unidade compílase **dúas veces** co mesmo perfil e a mesma UnitVersionId. **Antes da segunda**, recapturar os bytes e comprobar que a UnitVersionId non cambiou. Comparar os listings normalizando só cabeceiras de data, hora e páxina, con regra rexistrada (análogo a 7.2.1) | Reproducibilidade por unidade |
| 10 | **Peche da Fase 1** | Ver 24.4 | Informe da Fase 1 |

### 24.4 Criterios de peche da Fase 1

1. As 34 unidades e os 16 controles e variantes teñen UnitVersionId.
2. Cada unidade ten dúas CompileRuns co mesmo resultado, ou unha diferenza explicada.
3. Ningunha unidade queda en EXT sen explicación.
4. Cada caso A ten unha clasificación de 5.4.1, con xustificación revisada por dúas persoas. A-02 pode quedar INCONCLUSIVE por PTF.
5. Prepárase unha proposta de nova versión de GOLD-FULL cos resultados A (**non** se aplica automaticamente: segue o proceso de revisión de GOLD-FULL).
6. Toda corrección de fontes está rexistrada.

---

## 25. Datos pendentes e primeira operación

### 25.1 Decisións e datos para confirmar

| ID | Pendente |
|---|---|
| D-F1-01 | Método de captura: **revisado en 26.1** (estado: PROVISIONAL, pendente de execución) |
| D-F1-09 | Número de rexistros independente: **revisado en 26.1** |
| D-F1-10 | Proba C-1/C-4: **preparada en 26.4 (F1-01b)** |
| D-F1-11 | Última modificación do membro: **revisado en 26.1** (non bloqueante) |
| D-F1-02 | Lonxitude de rexistro e definición de campos: **revisado en 26.1** |
| D-F1-03 | Lista OPTION de PC-1 (22.4) e nome do parámetro de defines para PC-2 |
| D-F1-04 | Biblioteca: **revisado en 26.1** (pendente de confirmación humana) |
| D-F1-05 | Método de recuperación do listing como texto e identidade do spool |
| D-F1-06 | Redacción completa dos fontes ESB e das DDS `PFTST` e `PFEXT`, con revisión dobre |
| D-F1-07 | Inconsistencia READ (22.3) |
| D-F1-08 | Se P-10 e P-14 necesitan un perfil PC-1b |
| — | PTF de 5770WDS, job log e identificador de job: pendentes, **non bloqueantes** |

### 25.2 Primeira operación práctica da Fase 1 (F1-01)

> **Nota B-12:** a preparación definitiva de F1-01 está na secc. 26, que **substitúe** os detalles operativos de 25.2 e 25.3 cando difiran. 25.2 e 25.3 consérvanse como historial.

**Capturar os bytes do membro `SARTST/QRPGLESRC(T01)` e calcular a UnitVersionId da captura actual** co método de D-F1-01.

Por que primeiro:
- proba o método de captura que necesitan os 59 membros do corpus (57 RPG + 2 DDS) antes de transferir nada;
- deixa T01 cunha identidade de bytes antes de F1-02;
- comproba se o problema de SQL0418 afecta á captura.

**Que non fai:** non liga CR-20261123-001 a eses bytes (21.11). Como moito, permite intentar `RETROSPECTIVELY_CONSISTENT` comparando co texto do listing.

Despois, F1-02: recompilar T-01 con PC-1 (`SRCMBR(T01)` explícito) entre unha captura previa e unha recaptura posterior. É a primeira compilación que pode quedar `ESTABLISHED_BY_PROTOCOL`.

Forma orientativa da consulta (xa proposta antes; **PV, non executada**; nome do alias ilustrativo):

```sql
CREATE ALIAS SARTST.T01_ALIAS FOR SARTST.QRPGLESRC(T01);
SELECT RRN(A) AS RRN, SRCSEQ, SRCDAT, HEX(SRCDTA) AS SRCDTA_HEX
  FROM SARTST.T01_ALIAS A
  ORDER BY RRN(A);
```

- O alias créase na biblioteca do laboratorio, onde está permitido (en 6.3 o alias só estaba prohibido nas bibliotecas analizadas do cliente).
- Que a consulta cumpra C-1..C-5 é **PV** (22.1.1).
- O hash calcúlase localmente sobre os bytes descodificados do hexadecimal, en orde, segundo a definición de H-SOURCE-BYTES (6.3.1).
- Se a consulta falla (p. ex. SQL0418), rexístrase a mensaxe e decídese a alternativa, sen diagnosticala aquí.

### 25.3 Criterio de aceptación de F1-01 (precisión B-11)

| # | Comprobación | Verificable por |
|---|---|---|
| A1 | A captura execútase e rexístrase como SourceCapture: método, ferramenta, data e hora, CCSID do job, texto da consulta, resultado completo gardado como ficheiro con hash | Rexistro |
| A2 | O número de filas é igual ao número de rexistros do membro segundo unha fonte independente (D-F1-09). Se esa fonte non está dispoñible, rexístrase como non comprobado | C-3 |
| A3 | Todas as filas teñen `SRCDTA_HEX` de lonxitude `2 × L`, con L constante e igual á lonxitude do campo `SRCDTA` se se coñece (D-F1-02) | C-2 |
| A4 | Unha segunda captura inmediata (novo CaptureId) dá **o mesmo hash** | C-5 |
| A5 | Descodificar os bytes co CCSID 284 dá un texto coherente co fonte coñecido de T-01, baixo unha política declarada (brancos finais). É unha comprobación de cordura, non de identidade de bytes | Comparación de texto |
| A6 | Rexístrase a data e hora do último cambio do membro, se o mecanismo está dispoñible (D-F1-11). Se non, "non dispoñible" | Metadatos |

**Resultados:**
- **ACCEPTED:** A1, A3, A4 e A5 cumpridos (e A2 cumprido ou rexistrado como non comprobado). A UnitVersionId queda creada con estado `CAPTURE_METHOD_UNVALIDATED` ata D-F1-10.
- **REJECTED:** falla A3, A4 ou A5. O método non se usa e avalíase a alternativa.
- **BLOCKED:** a consulta non se pode executar (p. ex. SQL0418). Rexístrase e cámbiase de método.

**En ningún caso** o resultado de F1-01 establece a identidade dos bytes de CR-20261123-001.

---

## 26. Preparación definitiva de F1-01 (B-12)

**Alcance:** só F1-01, sobre `SARTST/QRPGLESRC(T01)`, e a súa proba de validación do método F1-01b. **Non** se compila nada, non se modifica o corpus e non se avanza a F1-02.

- Todas as consultas e comandos desta sección son **orientativos (PV-LAB-SQL / PV-LAB-CMD)**. Ningún foi executado.
- **[B-13]** Os nomes de columnas dos catálogos teñen agora a etiqueta de cada caso en 26.3 (CD coa colección de documentación e a data de consulta, ou PV). Os non verificados para 7.4 seguen PV. O paso P0 mantense: comproba no propio sistema que columnas ten cada catálogo antes de usalo, tamén nos casos CD.
- **Contexto que se mantén:** CR-20261123-001 segue `UNLINKED` (21.11). F1-01 non pode cambialo a ESTABLISHED. Como moito achega evidencia para `RETROSPECTIVELY_CONSISTENT` **[B-13]** (A5, A6a e A6b; regra en 26.7.6).

### 26.1 Decisións revisadas

| ID | Decisión (Proposta) | Estado |
|---|---|---|
| **D-F1-01** Método | Ruta **R-SQL-HEX**: alias de membro + consulta con `HEX(SRCDTA)`, ordenada por número relativo de rexistro, executada desde ACS Run SQL Scripts. Detalle en 26.2. Se a consulta ou a creación do alias producen SQL0418 ou outro erro: **conservar o erro literal e deter esta ruta**. Non se diagnostica a causa nin se dá por válido ningún método alternativo sen probalo | PROVISIONAL; viable mentres non se execute e falle |
| **D-F1-02** Definición do ficheiro | Obter a definición **real** de `SARTST/QRPGLESRC`: (a) catálogo SQL de columnas (Q2 en 26.3); (b) como contraste, a descrición de campos do ficheiro desde 5250 (comando de descrición de campos; nome e saída PV-LAB-CMD). Datos: lonxitude total do rexistro, nome, tipo, lonxitude e escala de cada campo, CCSID de `SRCDTA`. **Non** se substitúe por unha lonxitude estándar. Se non se pode obter → A3 `NOT_CHECKED` | PROVISIONAL |
| **D-F1-04** Biblioteca | Manter `SARTST` **se** o inventario de obxectos da biblioteca (Q1) mostra só obxectos da PoC, ou se a responsable confirma que é unha biblioteca de probas sen uso alleo. F1-01 crea **dous alias** (`T01_ALIAS` e `CAPT_ALIAS`) e **un membro** de validación (`CAPTST01`, 26.4). Se `SARTST` contén obxectos alleos, a alternativa é unha biblioteca dedicada (p. ex. `AIPOC`). Iso implicaría crear a biblioteca, un ficheiro fonte coa **mesma definición** ca `SARTST/QRPGLESRC` e copiar T01. **Copiar T01 crea outra UnitId e non serve para F1-01 sobre T01**, polo que a alternativa só se recomenda para os membros de fases posteriores | Pendente de confirmación humana |
| **D-F1-09** Número de rexistros | Fonte primaria: o número de rexistros do membro segundo a **descrición do membro desde 5250** (comando de descrición de ficheiro a nivel de membro; PV-LAB-CMD). Usa unha interface distinta da consulta de datos. Fonte secundaria: estatísticas de partición do catálogo SQL (Q3). Comparte a interface SQL, polo que se rexistra como **independencia débil**. **[B-13]** Os catro escenarios posibles e o seu resultado defínense en 26.7.2. Unha discrepancia que proceda só de Q3 non produce FAIL | PROVISIONAL |
| **D-F1-10** Bytes coñecidos | Proba F1-01b (26.4): membro de validación fóra do corpus, lido pola **mesma ruta** R-SQL-HEX e contrastado coa visualización hexadecimal de `DSPPFM` desde 5250. **[B-14]** `DSPPFM` é outra interface, non unha fonte independente dos bytes físicos: o que se comproba é a **concordancia entre interfaces** (26.4) | PROVISIONAL |
| **D-F1-11** Última modificación | Data e hora de cambio do membro segundo a descrición do membro (5250) e, se existe, segundo o catálogo de partición (Q3). **[B-13]** Avalíase en dous criterios separados: **A6a** (obtense e é estable durante a captura) e **A6b** (o valor é compatible co momento de CR-20261123-001). Ver 26.7.5. **[B-14]** Para A6b ten prioridade `LAST_SOURCE_UPDATE_TIMESTAMP` de Q3, se P0 confirma que existe e non é nulo (26.7.5). **Non** demostra identidade de bytes. Que o sistema actualice ese valor en todo cambio de datos é INF. Non bloqueante | PROVISIONAL |

### 26.2 R-SQL-HEX: que se consulta e que significa cada campo

**Consulta principal Q4 (orientativa; nome do alias ilustrativo; require denominación SQL na sesión):**

```sql
CREATE ALIAS SARTST.T01_ALIAS FOR SARTST.QRPGLESRC(T01);

SELECT RRN(A)                 AS RRN,
       SRCSEQ,
       SRCDAT,
       HEX(SRCDTA)            AS SRCDTA_HEX,
       LENGTH(HEX(SRCDTA))    AS SRCDTA_HEX_LEN,
       HEX(SRCSEQ)            AS SRCSEQ_HEX,
       HEX(SRCDAT)            AS SRCDAT_HEX
  FROM SARTST.T01_ALIAS A
  ORDER BY RRN(A);
```

| Campo | Que representa | Que permite comprobar | Que **non** demostra |
|---|---|---|---|
| `RRN` | Número relativo de rexistro no membro (INF) | Base da orde da captura; ocos (rexistros borrados) | Que sexa a orde na que o compilador le o membro |
| `SRCSEQ`, `SRCDAT` | **Valores** numéricos dos campos, tal como os devolve SQL | Monotonía e duplicados de SRCSEQ; datas | A súa representación almacenada |
| `SRCDTA_HEX` | Texto con dous díxitos hexadecimais por byte do valor de `SRCDTA` **tal como o entrega SQL** | Base de H-SOURCE-BYTES, descodificando os pares hexadecimais | Por si só, que non houbese conversión (C-1): iso proba F1-01b |
| `SRCDTA_HEX_LEN` | Lonxitude da cadea hexadecimal calculada no servidor | A3 (2 × L) | — |
| `SRCSEQ_HEX`, `SRCDAT_HEX` | Representación interna dos numéricos segundo `HEX` (comportamento sobre campos numéricos: PV) | Información diagnóstica para aproximarse á imaxe do rexistro | **Non** é a imaxe completa do rexistro: non se sabe se a concatenación coincide co rexistro almacenado (orde, separadores, outros bytes). **H-RECORD-IMAGE non se calcula en F1-01** |

**Que non se pode demostrar coa consulta soa:** C-1 (sen conversión), que a orde por RRN sexa a orde ordinal relevante (C-4), a imaxe do rexistro e a identidade histórica de CR-20261123-001.

**Orde e identidade dos rexistros:**
- A orde da captura defínese **só** por `ORDER BY RRN(A)`. Sen `ORDER BY`, a orde de SQL non se considera estable.
- O **ordinal** de cada rexistro na captura (1..N) é a súa posición no resultado ordenado por RRN. É o R de 6.3.1.
- **Orde lóxica e orde física son distintas:**
  - RRN é un número de rexistro do membro. Non se afirma que corresponda á orde física no disco;
  - SRCSEQ é un dato do rexistro, asignado polo editor ou pola ferramenta de transferencia. Pode estar duplicado ou non ser crecente.
- **SRCSEQ non se usa como chave de orde.** Se en orde RRN o SRCSEQ non é estritamente crecente, ou hai duplicados, rexístrase o diagnóstico `SRCSEQ_NOT_MONOTONIC` ou `SRCSEQ_DUPLICATE`. Para resolver que orde usa o compilador faría falta outra evidencia (as liñas e os números de secuencia do listing dunha compilación), que queda fóra de F1-01.
- Os ocos de RRN (rexistros borrados) rexístranse (`RRN_GAP`). A súa interpretación é PV.

**Contexto de conexión que se rexistra (A1):**
- versión de ACS;
- controlador e a súa versión (ACS usa o controlador JDBC do Toolbox: INF, rexístrase o que mostre a ferramenta);
- sistema e usuario;
- propiedades da conexión (denominación SQL ou de sistema, opcións de tradución, CCSID, se se poden ver);
- nome completo do job do servidor e CCSID do job (método de obtención PV: se non se obtén, "non rexistrado");
- data e hora de inicio e fin;
- texto exacto de cada sentenza executada.

### 26.3 Consultas auxiliares (orientativas)

| ID | Finalidade | Forma orientativa | Notas |
|---|---|---|---|
| **P0** | Comprobar as columnas dispoñibles de cada catálogo antes de usalo | `SELECT * FROM <catálogo> FETCH FIRST 1 ROW ONLY` para `QSYS2.SYSCOLUMNS`, `QSYS2.SYSFILES` **[B-13]**, `QSYS2.SYSPARTITIONSTAT` e `QSYS2.OBJECT_STATISTICS` (esta última é unha función de táboa e non se consulta así; a súa forma de invocación é PV-LAB-SQL) | Se un catálogo non existe ou non é accesible, rexístrase o erro literal e úsase a alternativa 5250. **[B-13]** P0 tamén se fai para os catálogos con columnas CD: a documentación non substitúe a comprobación no sistema |
| **Q1** | Inventario de `SARTST` (D-F1-04) | Función de estatísticas de obxectos sobre a biblioteca `SARTST` e todos os tipos (6.5.1 lembra o aviso SQL 01548 por autoridade parcial: rexistralo se aparece) | Ou o comando de traballo con obxectos de 5250 |
| **Q2** | Definición de campos (D-F1-02) | `SELECT COLUMN_NAME, ORDINAL_POSITION, DATA_TYPE, LENGTH, NUMERIC_SCALE, CCSID FROM QSYS2.SYSCOLUMNS WHERE TABLE_SCHEMA='SARTST' AND TABLE_NAME='QRPGLESRC' ORDER BY ORDINAL_POSITION` | **[B-13]** Ver 26.3.1: as seis columnas e `CCSID` están documentadas en `SYSCOLUMNS` (CD, colección 7.4). Mantense `SYSCOLUMNS`. Contraste: descrición de campos desde 5250 |
| **Q2b** **[B-13]** | Lonxitude do rexistro e CCSID común do ficheiro (D-F1-02) | `SELECT * FROM QSYS2.SYSFILES WHERE TABLE_SCHEMA='SARTST' AND TABLE_NAME='QRPGLESRC'` | Columnas candidatas `RECORD_LENGTH`, `MAXIMUM_RECORD_LENGTH`, `COMMON_CCSID`, `FILE_TYPE`, `NUMBER_MEMBERS` (CD, colección 7.4). **Dispoñibilidade de `SYSFILES` no sistema de probas: PV** (26.3.1). Se non existe → só 5250. Contraste: descrición do ficheiro desde 5250 |
| **Q3** | Número de rexistros e última modificación do membro (D-F1-09, D-F1-11) | `SELECT * FROM QSYS2.SYSPARTITIONSTAT WHERE TABLE_SCHEMA='SARTST' AND TABLE_NAME='QRPGLESRC' AND TABLE_PARTITION='T01'` | **[B-14]** `TABLE_PARTITION`, `NUMBER_ROWS` (filas válidas), `NUMBER_DELETED_ROWS` (rexistros eliminados), `LAST_CHANGE_TIMESTAMP`, `LAST_SOURCE_UPDATE_TIMESTAMP`, `SOURCE_TYPE`: **CD para 7.1** (lido) e **CD-R para 7.4** (páxina da colección 7.4 identificada, pero non se puido ler; ver 26.3.1). **[B-15]** Segue en CD-R: os novos intentos de lectura das dúas referencias 7.4 tamén fallaron. Mantense `SELECT *` e a dispoñibilidade real confírmase en P0 |

#### 26.3.1 Verificación documental de Q2, Q2b e Q3 [B-13]

Consulta feita o 23/11/2026 en IBM Documentation. **Ningunha consulta se executou no sistema.**

| Vista | Que se verificou | Etiqueta | Observacións |
|---|---|---|---|
| `QSYS2.SYSCOLUMNS` | Columnas `COLUMN_NAME`, `TABLE_SCHEMA`, `TABLE_NAME`, `ORDINAL_POSITION`, `DATA_TYPE`, `LENGTH`, `NUMERIC_SCALE`, `CCSID` (este último descrito como o CCSID das columnas CHAR, VARCHAR etc.). Tamén `SYSTEM_TABLE_SCHEMA` e `SYSTEM_TABLE_NAME` | **CD** (colección `ssw_ibm_i_74`) | O texto da páxina non nomea a release. A release dedúcese da colección de documentación en que está publicada. Ese matiz queda rexistrado |
| `QSYS2.SYSCOLUMNS2` | Tamén ten `CCSID` coa mesma descrición. A documentación di que, para unha soa táboa, adoita ter mellor rendemento ca `SYSCOLUMNS` e que ten algúns atributos máis | **CD** (colección 7.4) | **Decisión (Proposta):** manter `SYSCOLUMNS` en Q2. Para un ficheiro de tres campos, o rendemento non importa, e as columnas necesarias están nas dúas vistas. `SYSCOLUMNS2` non achega ningún dato que F1-01 necesite. Os atributos adicionais non se listaron na páxina consultada |
| `QSYS2.SYSFILES` | `RECORD_LENGTH` ("lonxitude do formato de rexistro"), `MAXIMUM_RECORD_LENGTH`, `COMMON_CCSID` ("o CCSID usado cando todos os campos de tipo carácter, aberto e gráfico usan o mesmo CCSID"), `FILE_TYPE` (`DATA` / `SOURCE`), `NUMBER_MEMBERS` | **CD** (colección 7.4) para as columnas. **PV** para a dispoñibilidade | A páxina está marcada como contido engadido despois da publicación inicial da release ("Start of change"). Que PTF ou Technology Refresh a achega **non se verificou**. Por iso P0 decide se se usa |
| `QSYS2.SYSPARTITIONSTAT` | `TABLE_PARTITION` (nome do membro), `NUMBER_ROWS` ("número de filas válidas"), `NUMBER_DELETED_ROWS` ("número de filas eliminadas"), `LAST_CHANGE_TIMESTAMP` ("último cambio da partición ou membro"), `LAST_SOURCE_UPDATE_TIMESTAMP` ("último cambio de fonte nun membro fonte"; nulo se non é ficheiro fonte), `SOURCE_TYPE` | **[B-14]** **CD para 7.1** (texto lido). **CD-R para 7.4** | **[B-14]** A busca o 24/11/2026 atopou a páxina `rbafzcatsyspstat.htm` na colección `ssw_ibm_i_74`, pero dous intentos de lela fallaron por erro do sitio, igual ca o PDF da SQL Reference 7.4. Que a páxina 7.4 describe as catro columnas é unha referencia da usuaria (**CD-R**), non un cotexo propio. Consérvase o seu enderezo nas fontes. **Evolución dentro de 7.4 (CD, IBM Support):** a vista recibiu outras columnas co grupo **SF99704 Level 7**, polo que o conxunto de columnas depende do nivel de PTF. Iso reforza P0. Sobre que operacións actualizan cada timestamp, a súa base temporal ou a súa zona horaria, non se atopou nada documentado: **PV** |

**[B-15] Clasificación de `SYSPARTITIONSTAT` en tres niveis, que non se mesturan:**

O 24/11/2026 volvín intentar ler as dúas referencias oficiais 7.4 que indicou a usuaria. As dúas fallaron por erro do sitio e non se recuperou texto. Unha busca adicional non deu ningún outro enderezo 7.4 lexible para esta vista.

- `https://www.ibm.com/docs/ssw_ibm_i_74/db2/rbafzcatsyspstat.htm`: falla en tres intentos (B-14 e B-15);
- `https://www.ibm.com/docs/en/ssw_ibm_i_74/pdf/rbafzpdf.pdf` (IBM i 7.4, Db2 for i SQL Reference): falla en dous intentos (B-14 e B-15).

Por iso **ningunha columna pasa a CD para 7.4**: non se cotexou o texto de ningunha. As catro columnas teñen a mesma clasificación porque o motivo é o mesmo para todas.

| Columna | (1) Documentada para IBM i 7.4 | (2) Dispoñible no laboratorio | (3) Semántica operativa: que operacións a actualizan e se recolle toda modificación |
|---|---|---|---|
| `NUMBER_ROWS` | **CD-R** (referencia da usuaria; texto non lido). CD só para 7.1 | Sen comprobar: **P0** | Se a estatística está sempre actualizada: PV |
| `NUMBER_DELETED_ROWS` | **CD-R**. CD só para 7.1 | Sen comprobar: **P0** | Relación cos ocos de RRN: INF / PV |
| `LAST_CHANGE_TIMESTAMP` | **CD-R**. CD só para 7.1 | Sen comprobar: **P0** | Operacións que o actualizan, se recolle todas as vías de modificación, base temporal: **PV** |
| `LAST_SOURCE_UPDATE_TIMESTAMP` | **CD-R**. CD só para 7.1 | Sen comprobar: **P0**. Pode ser nulo | Que conta como "actualización de fonte", se recolle todas as vías (editor, copia, SQL, transferencia), base temporal: **PV** |

- O nivel (1) só pode pasar a CD cando se lea o texto da páxina 7.4.
- Un CD en (1) **non** resolvería nin (2) nin (3). (2) resólvese con P0 no sistema. (3) non se resolve en F1-01 e o seu efecto queda limitado polas regras de 26.7.5.
| `QSYS2.SYSTABLESTAT` | Ten `NUMBER_ROWS`, `NUMBER_DELETED_ROWS` e `LAST_CHANGE_TIMESTAMP` (colección 7.4) | CD (colección 7.4) | **Non se usa.** As súas estatísticas son a nivel de táboa, non de membro. Para un ficheiro fonte con varios membros non dá o reconto de T01 (que agregue os membros é INF) |

**Consecuencias para A2 e A6:**
- Para A2 a columna pertinente de Q3 é a de **filas válidas** (`NUMBER_ROWS` segundo 7.1). A de eliminadas **non** se suma: o resultado de Q4 só debe conter rexistros activos (INF). Os eliminados úsanse como contraste de `RRN_GAP`: se Q3 indica eliminados > 0 e Q4 non mostra ocos de RRN, ou ao revés, rexístrase `DELETED_COUNT_GAP_MISMATCH` como diagnóstico, **non** como FAIL. A relación entre eliminados e ocos de RRN é INF (podería afectala, por exemplo, unha reorganización).
- Para A6 hai dúas columnas temporais candidatas en Q3. Que a cambien as mesmas operacións, ou que coincidan coa data de cambio da descrición 5250, é PV. Rexístranse as dúas por separado e **non se combinan** (26.7.5). **[B-14]** Para A6b, `LAST_SOURCE_UPDATE_TIMESTAMP` é a fonte prioritaria porque a súa descrición se refire especificamente ao fonte dun membro fonte. Iso non significa que detecte todos os cambios: as operacións que a actualizan son PV.
- **Fonte para H-SOURCE-BYTES (26.5):** se Q2b está dispoñible, `RECORD_LENGTH` debería ser igual á suma das lonxitudes de almacenamento dos tres campos. A relación entre a lonxitude dos campos numéricos con zona ou empaquetados e o seu almacenamento en bytes é INF. Úsase como contraste de L, non como a súa fonte principal.

### 26.4 F1-01b — proba de bytes coñecidos (C-1 e C-4)

| Elemento | Proposta |
|---|---|
| Membro | `SARTST/QRPGLESRC(CAPTST01)`. **Mesmo ficheiro** ca T01, para que a definición e o CCSID sexan os mesmos. Fóra do corpus |
| Contido **pretendido** para C-1 | Varios rexistros con: (a) letras e díxitos básicos; (b) caracteres cuxa codificación EBCDIC difire entre CCSID 284 e outros CCSID habituais (p. ex. `Ñ`, `ñ`, `#`, `@`, `[`, `]`, `!`, `\|`; a táboa de bytes non se afirma aquí); (c) un rexistro con brancos finais e outro baleiro |
| Contido **pretendido** para C-4 | Rexistros cuxo SRCSEQ **non** siga a orde de RRN, se a ferramenta de carga o permite, e polo menos un rexistro borrado despois de crealo (para producir un oco de RRN) |
| Ruta probada | **A mesma ca en F1-01:** mesmo ACS, mesma conexión e controlador, mesmas propiedades, mesma consulta (Q4 sobre `CAPT_ALIAS`), mesmo export e mesmo script de descodificación |
| Interface de referencia **[B-14]** | `DSPPFM` sobre `SARTST/QRPGLESRC(CAPTST01)`. A documentación IBM (colección 7.4; o texto da páxina non nomea a release) di que `DSPPFM` mostra os rexistros **en arrival sequence**, aínda que o ficheiro teña chave, e que unha tecla de función permite ver os datos en carácter ou en **hexadecimal**: CD. A tecla concreta e a disposición da pantalla son PV-LAB-CMD (KB-5) |
| Alcance dun PASS | **[B-14]** Un PASS, se se obtén, será CE **só** de **concordancia entre dúas interfaces** (R-SQL-HEX e `DSPPFM`), e só para: esta ruta (26.4, fila "Ruta probada"), o ficheiro `SARTST/QRPGLESRC`, CCSID 284, este sistema 7.4 co seu nivel de PTF (sen inventariar: 21) e **os patróns probados**, é dicir, os valores de byte presentes na referencia (26.4.3) e as situacións de orde creadas (oco de RRN, SRCSEQ fóra de orde). Non xeneraliza a outros ficheiros, CCSID, DBCS, sistemas, conexións nin outros valores de byte |
| Limitación | A visualización hexadecimal tamén é unha interface do sistema. A súa fidelidade aos bytes almacenados é INF, e por iso a independencia rexístrase como "interface distinta", non como verdade absoluta. **[B-13]** Unha discrepancia entre SQL e 5250 indica que polo menos unha das dúas interfaces non mostra os bytes almacenados, pero **non** indica cal. **[B-14]** Unha concordancia **non** demostra os bytes físicos almacenados: unha transformación que afecte igual ás dúas interfaces non se detectaría. Tampouco demostra que non haxa conversión en xeral, só que non se observou nesta ruta e cos patróns probados |

**[B-13] Principio:** o contido que se quería escribir **non** é evidencia do contido almacenado. A ferramenta de creación (editor 5250, transferencia, sentenza SQL...) pode eliminar brancos finais, transformar ou substituír caracteres, ou asignar SRCSEQ distintos dos pretendidos. A referencia de C-1 e C-4 é **o que mostra a visualización hexadecimal 5250 (`DSPPFM`) despois da creación** **[B-14]**, non o contido pretendido.

#### 26.4.1 Documentación do método de creación [B-13]

Antes de crear `CAPTST01`, e no momento de facelo, rexístrase:

| Dato | Contido |
|---|---|
| Ferramenta | Nome e versión (p. ex. editor de fonte 5250, ferramenta de transferencia de ACS, sentenza SQL). Se se usa SQL para inserir, é a mesma familia de interface ca a ruta probada, e iso rexístrase como **perda de independencia na creación** |
| Configuración | Emulador e CCSID da sesión 5250 ou do cliente, opcións de tradución, teclado. O que non se poida ver rexístrase como "non rexistrado" |
| Secuencia | Orde en que se teclearon ou cargaron os rexistros e en que se borrou o rexistro destinado a producir o oco |
| SRCSEQ | Se a ferramenta permitiu fixar SRCSEQ ou os asignou ela. Neste último caso, os valores pretendidos non se usan como referencia |
| Incidencias | Avisos, substitucións visibles ou caracteres que a ferramenta non aceptou, coa súa mensaxe literal |

#### 26.4.2 Conservación do contido pretendido [B-13]

- Antes da creación gárdase un ficheiro local `CAPTST01_intended` con: número de rexistro pretendido, SRCSEQ pretendido (se procede), texto pretendido en UTF-8 e, por separado, a lonxitude pretendida incluídos os brancos finais (os brancos finais non se ven nun texto). Calcúlase e gárdase o seu hash.
- Se se queren anotar os **bytes esperados** en CCSID 284 para os caracteres do grupo (b), hai que indicar a fonte documental da táboa de códigos. Sen fonte, os bytes esperados son INF e só se usan para diagnóstico.
- A comparación entre o pretendido e a referencia 5250 **non forma parte de C-1**. Só serve para detectar transformacións na creación (`CREATION_TRANSFORMED`, por rexistro e posición). Unha transformación na creación non é un FAIL do método de captura: reduce os caracteres que poden participar en C-1.

#### 26.4.3 Cando se consideran coñecidos os bytes de referencia [B-13]

Un byte da referencia é **coñecido** se cumpre todo o seguinte:

| # | Condición |
|---|---|
| KB-1 | Leuse da visualización hexadecimal 5250 de `CAPTST01` feita **despois** da creación, non deducido do carácter pretendido nin dunha táboa de códigos |
| KB-2 | O rexistro que o contén capturouse completo: as L posicións de `SRCDTA`, en captura de pantalla ou transcrición verificada por unha segunda persoa. Se a visualización mostra o rexistro en varias pantallas, consérvanse todas |
| KB-3 | O membro non cambiou entre a visualización 5250 e a captura Q4. Compróbase coa data de cambio da descrición do membro antes da visualización e despois de Q4 (mesmo método ca A6a). Se non se pode comprobar, rexístrase e **ningún** byte cumpre KB-3 → C-1 e C-4 = `NOT_CHECKED` |
| KB-4 | O número de rexistros da visualización coincide coa descrición do membro (se está dispoñible) e coas filas de Q4. Se non coincide, os rexistros non emparellados non teñen referencia coñecida |
| KB-5 | A posición do byte dentro de `SRCDTA` identifícase sen ambigüidade na visualización. A correspondencia entre as columnas da pantalla e as posicións dos campos é PV-LAB-CMD e debe quedar documentada pola persoa que executa a proba coa primeira pantalla |

#### 26.4.4 Que caracteres e bytes participan en C-1 [B-13]

- **Participan** todos os bytes coñecidos (26.4.3) de todos os rexistros emparellados, incluídos os `X'40'` (branco EBCDIC: INF) das posicións finais, **só se** a visualización mostra esas posicións. Un rexistro baleiro participa como L bytes se a visualización os mostra.
- **Caracteres discriminantes:** son as posicións cuxo carácter pretendido era do grupo (b) e cuxa referencia **non** é un branco nin un carácter de substitución. Que byte é o de substitución en CCSID 284 é INF (non se afirma). O informe lista os valores de byte distintos que se probaron.
- Se un carácter do grupo (b) quedou transformado na creación, a súa posición participa co byte que mostra a referencia, pero **non** conta como discriminante.

#### 26.4.5 Estados de C-1 e C-4 [B-13]

**[B-14] Definicións precisas:**
- **C-1 — concordancia de representación hexadecimal:** os bytes obtidos descodificando `SRCDTA_HEX` de R-SQL-HEX coinciden cos díxitos hexadecimais que mostra `DSPPFM` para as mesmas posicións. **Non** é unha proba de que eses sexan os bytes físicos almacenados.
- **C-4 — concordancia de orde:** a orde por `RRN` de Q4 coincide coa **arrival sequence** que mostra `DSPPFM`. Que a arrival sequence de `DSPPFM` corresponda ao número relativo de rexistro de SQL é INF. Por iso C-4 comproba a concordancia entre as dúas interfaces, non a orde física nin a orde de lectura do compilador.
  - **[B-15]** C-4 é unha **comprobación empírica acoutada**: compara a orde obtida con `ORDER BY RRN(A)` en Q4 coa arrival sequence que se **observa** en `DSPPFM` para `CAPTST01`, nesta execución.
  - Un PASS **non** establece unha regra xeral sobre a correspondencia entre RRN e a orde física ou lóxica dos rexistros, nin para outros membros ou ficheiros. Tamén se limita ao ficheiro, ao sistema, ao CCSID 284, á ruta de captura, ao nivel de PTF (sen inventariar) e aos patróns probados (fila "Alcance dun PASS" de 26.4).
  - **Seguen PV,** porque non hai documentación consultada nin proba que os cubra:
    - o efecto dos rexistros eliminados sobre a arrival sequence e sobre o RRN, máis aló do oco creado na proba;
    - a reutilización do espazo de rexistros eliminados, se o ficheiro a ten activada. O atributo e o seu valor en `SARTST/QRPGLESRC` non se comprobaron;
    - o efecto de reorganizacións, copias ou restauracións do membro;
    - a orde con que le o membro o compilador.
  - Se a proba non produce un oco de RRN, C-4 queda PARTIALLY_CHECKED (táboa seguinte, sen cambios).

| Criterio | PASS | PARTIALLY_CHECKED | NOT_CHECKED | FAIL |
|---|---|---|---|---|
| **C-1** | Todos os bytes participantes son idénticos aos bytes descodificados de `SRCDTA_HEX`, **e** hai polo menos un carácter discriminante por cada carácter do grupo (b) pretendido | Todos os bytes participantes son idénticos, pero falta algún carácter discriminante (transformado na creación), ou algúns rexistros non teñen referencia coñecida (KB-2/KB-4). Indícase o que se cubriu | Non hai ningún byte coñecido (p. ex. KB-3 non comprobable, ou non se puido obter a visualización) | Algún byte participante difire. Non se atribúe o erro a ningunha das dúas interfaces |
| **C-4** | A orde RRN de Q4 coincide coa orde da visualización 5250, hai polo menos un oco de RRN rexistrado, e hai polo menos un SRCSEQ fóra de orde **na referencia** | A orde coincide, pero falta o oco ou o SRCSEQ fóra de orde (a ferramenta non permitiu crealos, ou asignou outros SRCSEQ) | A visualización non permite identificar a orde ou o número relativo de cada rexistro | A orde difire |

C-4 **non** proba a orde que usa o compilador. **[B-14]** Na táboa, "visualización 5250" significa a visualización de `DSPPFM` (en hexadecimal para C-1 e en arrival sequence para C-4). Os PASS desta táboa teñen o alcance limitado da fila "Alcance dun PASS" de 26.4.

**Efecto:** `CAPTURE_METHOD_UNVALIDATED` só se elimina se C-1 **e** C-4 dan PASS (sen cambios respecto de 22.1.1). Con PARTIALLY_CHECKED mantense o estado e anótase a cobertura acadada. Que un resultado parcial poida bastar para algún uso posterior é unha decisión aberta, non tomada aquí.

### 26.5 Catro hashes distintos

| Hash | Entrada | Uso | Estado en F1-01 |
|---|---|---|---|
| **H-SOURCE-BYTES** (base de UnitVersionId; 6.3.1) | **[B-13]** Segundo unha das dúas regras de 26.5.1, co identificador da regra incluído na entrada | Identidade da versión capturada | Calcúlase. Só a regra `HSB-FIXED-L` pode producir unha identidade non provisional |
| **H-HEXDUMP** | Bytes do ficheiro exportado coa saída da consulta | Integridade da evidencia gardada | Calcúlase; **non** é identidade do fonte |
| **H-RECORD-IMAGE** | Imaxe completa do rexistro | — | **Non calculable** con R-SQL-HEX |
| **H-DECODED-TEXT** | Texto obtido descodificando os bytes co CCSID 284 cun conversor declarado (nome e versión do conversor local rexistrados) | A5; comparación co listing | Calcúlase; depende do conversor |

#### 26.5.1 Regras de codificación de H-SOURCE-BYTES [B-13]

Proposta. O algoritmo de hash rexístrase co resultado (proposto: SHA-256). Os bytes de cada rexistro obtéñense descodificando cada par de `SRCDTA_HEX`. Se a lonxitude dunha cadea hexadecimal é impar ou contén un carácter que non é hexadecimal, emítese `HEX_DECODE_ERROR` para ese rexistro e **non se calcula ningún H-SOURCE-BYTES**.

| Regra | Cando se aplica | Entrada exacta do hash |
|---|---|---|
| `HSB-FIXED-L` | A3 = PASS (L coñecida e todas as filas con 2 × L díxitos) | Etiqueta ASCII `HSB-FIXED-L` + byte `X'0A'` + L en 4 bytes (enteiro sen signo, orde *big-endian*) + bytes do rexistro 1 + ... + bytes do rexistro N, en orde ordinal (26.2), sen separadores |
| `HSB-LENPREFIX-U32BE` | A3 = NOT_CHECKED ou FAIL | Etiqueta ASCII `HSB-LENPREFIX-U32BE` + byte `X'0A'` + para cada rexistro en orde ordinal: lonxitude en bytes (`LENGTH(SRCDTA_HEX)/2`) en 4 bytes (enteiro sen signo, orde *big-endian*) + bytes do rexistro |

**Por que non é ambigua:**
- O prefixo de lonxitude ten un tamaño fixo e unha orde de bytes declarada, polo que unha secuencia de rexistros só se pode descompoñer dunha maneira.
- 4 bytes chegan para calquera lonxitude de campo posible en IBM i (INF: o límite real é moito menor).
- Incluír a etiqueta da regra impide que dúas regras distintas produzan o mesmo hash sobre a mesma entrada. Os hashes calculados con regras distintas **non se comparan entre si**.
- O número de rexistros N queda determinado polo propio fluxo. En `HSB-FIXED-L` é a lonxitude total menos a cabeceira, dividida entre L.

**Validación da codificación (antes de usala):**
- O script local inclúe unha proba con vectores construídos a man: polo menos dous rexistros de lonxitudes distintas, un rexistro baleiro e un caso en que dúas segmentacións distintas dos mesmos bytes deben dar hashes distintos.
- Gárdanse os vectores, o resultado e a versión do script. Esta proba é **local**: valida o script, non o IBM i.
- Se a proba non se executou ou falla, H-SOURCE-BYTES rexístrase como `ENCODING_UNVALIDATED` e non se usa como identidade.

**Estado da identidade:**
- Con `HSB-LENPREFIX-U32BE` a identidade queda como `PROVISIONAL_LENGTH_UNKNOWN`. **Non crea unha UnitVersionId definitiva.** Isto é coherente con que A3 NOT_CHECKED leve F1-01a a `INCOMPLETE` (26.7.7).
- **Limitación:** a lonxitude por rexistro é a que entrega SQL, non unha L verificada contra a definición do ficheiro. Se SQL truncase ou recortase o valor, o hash reflectiría ese valor truncado sen detectalo. Por iso esta regra só serve para conservar e comparar capturas feitas pola mesma ruta.

#### 26.5.2 Conservación (para recalcular e auditar) [B-13: só se lle dá rótulo; contido sen cambios]
- texto exacto das sentenzas;
- saída íntegra exportada, cun formato e unha configuración de exportación rexistrados (os díxitos hexadecimais son ASCII, polo que a exportación non debería alterar o seu valor: INF);
- script local de descodificación e hash, coa súa versión;
- saídas de P0, Q1, Q2 e Q3;
- capturas e transcricións das pantallas 5250;
- os catro hashes coa regra de cálculo de cada un.

### 26.6 Procedemento paso a paso

| # | Paso | Ferramenta | Condición de detención |
|---|---|---|---|
| 0 | Confirmar D-F1-04 (Q1 ou confirmación humana). Comprobar que T01 non se modificou desde 21.3 (sen editalo en ningún momento) | ACS ou 5250 | Se `SARTST` non é adecuada → deter e decidir (26.1) |
| 1 | Abrir unha sesión **nova** de ACS Run SQL Scripts; rexistrar o contexto de 26.2 | ACS | — |
| 2 | P0 para os tres catálogos | ACS | Se un catálogo falla, conservar o erro literal e usar a alternativa 5250 |
| 3 | Q2 e descrición de campos e do ficheiro desde 5250 → L, tipos, CCSID e lonxitude do rexistro | ACS, 5250 | Se non se obtén → A3 NOT_CHECKED (non deter) |
| 4 | Descrición do membro T01 desde 5250 e Q3 → número de rexistros e data de cambio (**valor inicial** de A6a) | 5250, ACS | Se non se obtén → A2, A6a e A6b NOT_CHECKED (non deter) |
| 5 | Crear `T01_ALIAS` | ACS | **Erro (p. ex. SQL0418) → conservar o texto literal, deter R-SQL-HEX. F1-01 = BLOCKED** |
| 6 | Q4 sobre `T01_ALIAS` → captura 1 (CaptureId 1); exportar | ACS | **Erro → conservar o texto literal, deter. BLOCKED** |
| 7 | Repetir Q4 inmediatamente → captura 2 (CaptureId 2); exportar | ACS | Idem |
| 8 | Repetir o paso 4 coas **mesmas fontes** (valor final de A6a) | 5250, ACS | **[B-13]** Se variou → `CHANGE_OBSERVED` (6.3.1). Este **intento** queda invalidado e consérvase. Repítense os pasos 4 a 8 como novo intento, ata un **máximo de 3 intentos**. Despois do terceiro → A4 `BLOCKED` (`UNSTABLE_SOURCE_OBSERVED`), F1-01a = BLOCKED (26.7.4) |
| 9 | Localmente: descodificar, calcular os catro hashes das dúas capturas e comparar co listing de CR-20261123-001 (A5) | Local | — |
| 10 | Avaliar A1–A6 (26.7) e rexistrar o resultado de F1-01a | Local | — |
| 11 | **F1-01b** **[B-13]:** (a) gardar `CAPTST01_intended` co seu hash (26.4.2); (b) crear `CAPTST01` documentando o método (26.4.1); (c) descrición do membro (data de cambio e número de rexistros); (d) visualización hexadecimal 5250 completa; (e) `CAPT_ALIAS` e Q4; (f) descrición do membro de novo (KB-3); (g) comparar localmente segundo 26.4.3–26.4.5 | 5250, ACS, local | Erro na mesma ruta → BLOCKED de F1-01b; F1-01a mantén o seu resultado e o estado `CAPTURE_METHOD_UNVALIDATED`. Cambio entre (c) e (f) → repetir (c)–(f) unha vez; se volve cambiar, C-1 e C-4 = NOT_CHECKED |
| 12 | Decidir se se conservan ou se borran os alias e `CAPTST01` (acordado en D-F1-04); rexistrar a decisión | — | — |

### 26.7 Avaliación A1–A6 (revisada)

**Estados por criterio:**
- `PASS`;
- `FAIL`;
- `NOT_CHECKED`: a evidencia non se puido obter, **sen** que iso sexa un fallo do método;
- `BLOCKED`: a ruta de captura non se puido executar.
- **[B-13]** `INCONCLUSIVE` (A2, A6b): hai evidencia, pero as fontes discrepan e non se pode decidir sen atribuír unha causa non demostrada.
- **[B-13]** `PARTIAL` (A5): a comparación fíxose, non hai diferenzas, pero non cobre todos os rexistros.
- **[B-13]** A6a e A6b usan estados propios (26.7.5) porque non avalían a captura, senón o seu contexto temporal.

#### 26.7.1 Táboa de criterios

| # | Que se comproba | Evidencia | Como se obtén | PASS | FAIL | NOT_CHECKED / BLOCKED | Fóra do alcance |
|---|---|---|---|---|---|---|---|
| A1 | A captura existe e é auditable | Contexto 26.2, sentenzas, saída exportada con H-HEXDUMP | Pasos 1, 6, 7 | Todo rexistrado e gardado | Falta a saída ou o texto da sentenza | BLOCKED se 5 ou 6 fallan | Calidade dos bytes |
| A2 | Número de filas = número de rexistros do membro (C-3) | Descrición do membro (5250) e/ou Q3 | Pasos 4 e 8 | **[B-13]** Segundo os escenarios de 26.7.2 | Segundo 26.7.2 (só contra 5250) | NOT_CHECKED se ningunha fonte está dispoñible; INCONCLUSIVE en 26.7.2 | Que o alias apunte ao membro correcto máis aló do reconto |
| A3 | Todas as filas teñen `SRCDTA_HEX_LEN` = 2 × L, con L tomado da definición real | Q2 / descrición de campos; `SRCDTA_HEX_LEN` | Pasos 3 e 6 | Igualdade en todas as filas | Algunha fila distinta | NOT_CHECKED se L non se obtén (non se substitúe por unha lonxitude estándar) | Que os bytes sexan os almacenados (C-1) |
| A4 | Reproducibilidade inmediata (C-5) | H-SOURCE-BYTES das capturas 1 e 2 do intento válido | Pasos 4–9 | **[B-13]** Segundo 26.7.4 | Segundo 26.7.4 | BLOCKED se a captura 2 falla ou se se esgota o límite de intentos (26.7.4) | Reproducibilidade noutra sesión ou noutro día |
| A5 | Coherencia textual con T-01 | H-DECODED-TEXT, liñas fonte do listing de CR-20261123-001 | Paso 9 | **[B-13]** Extracción, normalización e emparellamento segundo 26.7.3: todos os rexistros emparellados, sen omisións nin diferenzas | Algunha liña emparellada difire despois da normalización permitida | NOT_CHECKED se o listing non está gardado como texto; PARTIAL segundo 26.7.3 | **Identidade de bytes** e identidade histórica de CR-20261123-001 (A5 PASS só achega coherencia para `RETROSPECTIVELY_CONSISTENT`) |
| **A6a** **[B-13]** | Obtención e estabilidade do metadato de cambio durante a captura | Descrición do membro / Q3 | Pasos 4 e 8 de cada intento | `STABLE` (26.7.5) | `CHANGE_OBSERVED` → intento invalidado (26.7.4) | NOT_CHECKED se non se obtén nos dous pasos coa mesma fonte | Que non houbese cambios e reversións non reflectidos no valor |
| **A6b** **[B-13]** | Compatibilidade temporal do valor co momento de CR-20261123-001 | Valor de A6a; data e hora da compilación (23/11/2026 09:35:03) | Paso 9 | `COMPATIBLE` (26.7.5) | `INCOMPATIBLE` (non é un FAIL da captura) | NOT_CHECKED; INCONCLUSIVE se as fontes discrepan | Identidade histórica dos bytes |

#### 26.7.2 A2: escenarios de reconto [B-13]

Cada fonte rexístrase coa súa procedencia (interface, sentenza ou pantalla, paso, hora) e o seu grao de independencia respecto de Q4: **forte** para a descrición do membro 5250 (outra interface) e **débil** para Q3 (mesma interface SQL; a súa estatística podería non estar actualizada: INF). N(Q4) = número de filas da captura; N(5250) e N(Q3) = número de rexistros válidos segundo cada fonte (26.3.1).

| # | Escenario | A2 | Rexistro |
|---|---|---|---|
| E1 | 5250 dispoñible e N(Q4) = N(5250) | PASS (independencia forte) | Se Q3 tamén está dispoñible, anótase se coincide |
| E1' | 5250 dispoñible e N(Q4) ≠ N(5250) | **FAIL** | É a única discrepancia que produce FAIL. Non se atribúe causa |
| E2 | Só Q3 dispoñible e N(Q4) = N(Q3) | PASS (independencia **débil**) | Indícase expresamente que non houbo contraste por outra interface |
| E2' | Só Q3 dispoñible e N(Q4) ≠ N(Q3) | **INCONCLUSIVE**, non FAIL | `COUNT_DISCREPANCY_SQL_STATS`. A discrepancia procede só de estatísticas SQL |
| E3 | Q3 e 5250 discrepan entre si | Decídese **só** contra 5250 (E1 ou E1') | `COUNT_SOURCE_DISCREPANCY` con ambos valores. Non se decide cal das dúas é a correcta |
| E4 | Ningunha fonte independente dispoñible | NOT_CHECKED | Non se usa o propio N(Q4) como confirmación |

Se o reconto da mesma fonte cambia entre os pasos 4 e 8, iso trátase como `CHANGE_OBSERVED` (26.7.4), non como discrepancia de A2.

#### 26.7.3 A5: extracción do listing, normalización e comparación [B-13]

**Artefactos de entrada:**
- o listing de CR-20261123-001 gardado como texto, co seu hash e co método de conversión desde o spool (D-F1-05);
- o texto descodificado da captura válida (H-DECODED-TEXT), un elemento por rexistro, co seu ordinal, RRN e SRCSEQ.

**Identificación das liñas fonte do listing (Proposta; o formato exacto do listing é PV):**

1. **Delimitar a sección de fonte.** A persoa que avalía anota os marcadores de inicio e de fin da sección de fonte tal como aparecen **neste** listing (texto literal e número de liña do ficheiro). Non se presupón o texto deses marcadores.
2. **Determinar o deseño da liña fonte.** Coa primeira páxina da sección, anótanse as columnas do ficheiro de texto que ocupan o número de liña ou de instrución do listing, o número de secuencia e o texto fonte. Esa definición de columnas aplícase igual a todo o listing e consérvase.
3. **Clasificar cada liña da sección** nunha destas clases, cunha regra rexistrada para cada unha:
   - `SRC_LINE`: liña fonte do membro T01;
   - `PAGE_HEADER` / `PAGE_NUMBER` / `RULER`: cabeceiras, números de páxina e regras de columnas que se repiten por páxina;
   - `MESSAGE`: mensaxes do compilador intercaladas;
   - `GENERATED`: liñas que non pertencen ao membro T01. Con `*SHOWCPY` e `*EXPDDS` activos (21), o listing pode mostrar liñas de membros copiados e de DDS expandidas. A forma de distinguilas (columna de identificador de fonte, marcas, sangría) é PV e documéntase coa primeira aparición;
   - `UNCLASSIFIED`: calquera liña que non encaixe. **Non se descarta en silencio:** lístase.
4. Se hai liñas `UNCLASSIFIED` dentro da sección de fonte, A5 non pode ser PASS ata que a persoa que avalía as clasifique con xustificación rexistrada.

**Emparellamento:** as `SRC_LINE` emparéllanse cos rexistros da captura **en orde**. O número de secuencia do listing compárase co SRCSEQ do rexistro como comprobación, non como chave. Se SRCSEQ está duplicado ou non é monótono (26.2), o emparellamento faise só por orde e rexístrase. Como o listing usa `*NOSHOWSKP` (21), as liñas saltadas por compilación condicional poden non aparecer. Os rexistros da captura sen liña correspondente rexístranse como `LISTING_OMITTED`; as liñas do listing sen rexistro, como `LISTING_EXTRA`. A causa dunha omisión **non** se atribúe.

**Normalización permitida (aplícase igual aos dous lados e rexístrase):**

| ID | Normalización | Permitida | Condición |
|---|---|---|---|
| N-1 | Brancos finais | Si: elimínanse os brancos finais de cada liña | O número de brancos eliminados por liña consérvase no informe |
| N-2 | Saltos de liña | Si: CRLF, LF ou fin de rexistro tómanse como fin de liña | — |
| N-3 | Conversión de CCSID | Os dous lados compáranse en Unicode. A captura convértese co conversor declarado para CCSID 284 (26.5). O listing, coa conversión con que se gardou | Se un carácter só coincide supoñendo unha conversión distinta, iso é unha **diferenza**, non unha normalización. O risco de que os dous lados compartan un erro de conversión rexístrase |
| N-4 | Reformateo | **Non.** Non se expanden tabulacións, non se cambian maiúsculas e minúsculas, non se colapsan brancos internos nin se reconstrúen liñas partidas | Se o listing parte ou trunca unha liña fonte, iso rexístrase como `LISTING_REFORMATTED` para esa liña, que non conta como coincidente |
| N-5 | Liñas omitidas | Non se normalizan: rexístranse (`LISTING_OMITTED`) | — |

**Estados de A5:**
- **PASS:** todos os rexistros da captura están emparellados cunha `SRC_LINE`, non hai `LISTING_OMITTED`, `LISTING_EXTRA`, `LISTING_REFORMATTED` nin `UNCLASSIFIED`, e todas as parellas son idénticas tras N-1..N-3.
- **PARTIAL:** non hai ningunha parella diferente, pero hai omisións, liñas reformateadas ou liñas sen clasificar.
- **FAIL:** algunha parella difire tras N-1..N-3, ou hai `LISTING_EXTRA`.
- **NOT_CHECKED:** non hai listing en texto ou non se pode delimitar a sección de fonte.

**Conservación:** listing orixinal sen modificar (con hash), ficheiro de liñas extraídas coa súa clase, definición de columnas, táboa de emparellamento, informe de diferenzas antes e despois de normalizar, e versión do script. **A normalización nunca substitúe o artefacto orixinal**, e o informe mostra todas as diferenzas eliminadas por N-1..N-3.

#### 26.7.4 A4: cambios durante as capturas e límite de repetición [B-13]

Un **intento** son os pasos 4 a 8 de 26.6: metadato inicial, captura 1, captura 2 e metadato final. **Límite: 3 intentos.** Todos os intentos e as súas capturas consérvanse, tamén os invalidados.

| # | Situación no intento | Resultado do intento | A4 |
|---|---|---|---|
| R1 | H-SOURCE-BYTES(1) = H-SOURCE-BYTES(2) e A6a = `STABLE` | Válido | PASS |
| R1' | Hashes iguais e A6a = NOT_CHECKED | Válido, sen control de cambios | PASS con nota `CHANGE_CONTROL_ABSENT` |
| R2 | Hashes distintos e A6a = `STABLE` ou NOT_CHECKED | Válido | **FAIL** (`CAPTURE_NOT_REPRODUCIBLE`). **Non se repite** para buscar un PASS. Non se atribúe a causa (non determinismo da ruta, cambio non reflectido no metadato ou outra) |
| R3 | A6a = `CHANGE_OBSERVED` (sexan os hashes iguais ou distintos) | **Invalidado** (`INVALIDATED_BY_CHANGE`) | Novo intento, se quedan |
| R4 | R3 nos 3 intentos | — | **BLOCKED** (`UNSTABLE_SOURCE_OBSERVED`). F1-01a = BLOCKED. Necesítase unha decisión humana antes de calquera nova tentativa. Non se atribúe a causa do cambio |

Só se avalían A3 e A5 sobre a captura 1 do intento válido. Os hashes de intentos invalidados non se comparan cos do intento válido para ningún criterio.

#### 26.7.5 A6a e A6b [B-13]

**A6a — obtención e estabilidade durante a captura.** Para cada fonte de metadato temporal (data de cambio da descrición 5250; e, se P0 as confirma, cada columna temporal de Q3 por separado):

| Estado | Condición |
|---|---|
| `STABLE` | O valor obtívose nos pasos 4 e 8 do intento **coa mesma fonte** e é idéntico |
| `CHANGE_OBSERVED` | Algunha fonte mostra un valor distinto entre os pasos 4 e 8 (tamén se cambia o reconto da mesma fonte) |
| `NOT_CHECKED` | Ningunha fonte deu valor nos dous pasos |

Se unha fonte dá `STABLE` e outra `CHANGE_OBSERVED`, o resultado é `CHANGE_OBSERVED`. Os valores de fontes distintas **non se comparan entre si** para A6a.

**A6b — compatibilidade co momento de CR-20261123-001.** Tómase como momento de referencia T_C = 23/11/2026 09:35:03, tal como consta para CR-20261123-001. Compárase co valor V de cada fonte con A6a `STABLE`. Supoñer que os dous valores proceden do mesmo reloxo do sistema e están na mesma zona horaria é INF; rexístrase.

**[B-14] Fontes e prioridade (Proposta):**

| Prioridade | Fonte | Xustificación | Etiqueta |
|---|---|---|---|
| S1 | Q3 `LAST_SOURCE_UPDATE_TIMESTAMP`, se P0 confirma que existe e non é nulo | A súa descrición refírese á última modificación **de fonte** dun membro fonte | Columna: CD 7.1, CD-R 7.4. Operacións que a actualizan: PV |
| S2 | Data e hora de cambio da descrición do membro desde 5250 | Outra interface | Significado exacto: PV-LAB-CMD |
| S3 | Q3 `LAST_CHANGE_TIMESTAMP` | Calquera cambio da partición ou membro. É máis amplo e pode cambiar por operacións que non modifican o texto (INF) | Columna: CD 7.1, CD-R 7.4 |

**Por que S1 non decide só:** ser máis específica fai que S1 sexa o mellor indicio dun cambio de fonte posterior. Pero non garante que capture todas as vías de modificación. Por iso S1 ten prioridade para **indicar** un cambio, mentres que para declarar a compatibilidade se esixe que ningunha fonte a contradiga.

**[B-14] Base temporal (condición TB):** T_C procede do listing e V de cada fonte. Non se verificou que estean na mesma zona horaria e base temporal (21, 26.3.1: PV).

**[B-15] Procedencia de cada valor:**

| Valor | Procedencia | Que sistema e que reloxo | Representación temporal |
|---|---|---|---|
| T_C = 23/11/2026 09:35:03 | Data e hora de creación de `SARTST/T01` **segundo o listing** de CR-20261123-001 (21, táboa do obxecto). Escribiuna o compilador no job de compilación | Sistema do laboratorio (IBM i 7.4) onde se compilou | Hora que lle mostra o sistema ao job de compilación. A zona horaria dese job **non se rexistrou**: o job log está pendente desde a Fase 0. **PV** |
| V(S1) `LAST_SOURCE_UPDATE_TIMESTAMP` | Valor que devolve Q3 en ACS | O IBM i ao que se conecta ACS. Que sexa o mesmo sistema ca o da compilación rexístrase coa conexión (26.2, A1) | `TIMESTAMP` SQL. Se é hora local do sistema, UTC ou a hora dun job: **PV**. Se o cliente ACS o transforma ao mostralo: **PV** |
| V(S2) data de cambio na descrición do membro (5250) | Pantalla ou spool do comando de descrición do membro | O IBM i da sesión 5250. Mesmo sistema: rexístrase | Data e hora mostradas ao job interactivo. Zona horaria dese job: **PV** |
| V(S3) `LAST_CHANGE_TIMESTAMP` | Igual ca S1 | Igual ca S1 | Igual ca S1 |

**[B-15] Análise:**
- **Se T_C e V proceden do mesmo sistema IBM i,** os dous derivan do mesmo reloxo do sistema (INF). Cando os dous instantes se expresan na **mesma** representación, a zona horaria non importa: a orde entre dous instantes non cambia por expresalos nunha mesma zona, sexa a hora local, UTC ou outra.
- A zona horaria **só importa** se T_C e V se expresan en representacións distintas. Por exemplo, o job de compilación nunha zona e o valor do catálogo noutra, ou un valor en UTC e outro en hora local, ou unha diferenza por cambio de horario de verán. Isto non está excluído, porque ningunha das representacións está verificada (táboa anterior).
- **A marxe de 26 h** cobre ese caso. Se as dúas son horas civís dalgunha zona entre UTC−12 e UTC+14 (INF; dato xeral, non de IBM), a diferenza entre representacións non pode superar 26 h. Por iso, unha distancia maior non pode invertir a orde.
- **A marxe non cobre** un desfase de reloxo entre sistemas distintos, nin un axuste manual da data ou hora do sistema entre a compilación e a captura, nin un valor que non sexa unha hora civil. Estes riscos residuais rexístranse.

**[B-15] Condicións de comparabilidade (reformulación da regra de 26 h; non se elimina):**

| Caso | Condicións | Veredicto da fonte |
|---|---|---|
| CT-1 Comparación robusta | (a) consta que T_C e V proceden do **mesmo sistema IBM i** (nome do sistema no listing e na conexión ACS ou na sesión 5250); **e** (b) \|V − T_C\| > 26 h | `BEFORE` ou `NOT_BEFORE`, segundo a orde. Rexístrase o risco residual de axuste do reloxo (INF) |
| CT-2 Comparación próxima verificada | (a) mesmo sistema; (b) \|V − T_C\| ≤ 26 h; **e** (c) evidencia rexistrada de que T_C e V están na mesma representación temporal (zona horaria do job de compilación e da fonte de V, ou contraste do mesmo instante nas dúas interfaces; método PV-LAB-CMD) | `BEFORE` ou `NOT_BEFORE` |
| CT-3 Próxima sen verificar | (a) e (b), pero sen (c) | `TIME_BASE_UNVERIFIED` |
| CT-4 Sistema non establecido | Non consta que T_C e V procedan do mesmo sistema | `TIME_BASE_UNVERIFIED`, sexa cal sexa a distancia. Un desfase entre reloxos de sistemas distintos non ten un límite coñecido |

- Como non se rexistrou a zona horaria do job de compilación, hoxe só CT-1 pode producir un veredicto. CT-2 require evidencia que aínda non existe.
- Unha fonte con `TIME_BASE_UNVERIFIED` leva A6b a `INCONCLUSIVE` (táboa seguinte, sen cambios).
- Non se supón que a hora local, UTC ou ningunha zona horaria estea verificada.

**Veredicto por fonte:** `BEFORE` (V < T_C), `NOT_BEFORE` (V ≥ T_C; un valor igual non permite ordenalos), `TIME_BASE_UNVERIFIED` ou `NO_VALUE`.

| Estado de A6b | Condición **[B-14]**, substitúe a de B-13 |
|---|---|
| `COMPATIBLE` | Todas as fontes con valor dan `BEFORE`, e polo menos unha é S1 ou S2 |
| `INCOMPATIBLE` | S1 dá `NOT_BEFORE`; ou, sen S1, todas as fontes con valor dan `NOT_BEFORE`. Rexístrase `CHANGE_AFTER_COMPILE_INDICATED`. Non é un FAIL da captura: a captura describe o estado actual |
| `INCONCLUSIVE` | Calquera outra combinación con algún valor. Por exemplo: S1 `BEFORE` e S3 `NOT_BEFORE`, onde houbo un cambio no membro que non consta como cambio de fonte, cunha causa que non se atribúe. Tamén se só hai S3, ou se algunha fonte dá `TIME_BASE_UNVERIFIED` |
| `NOT_CHECKED` | A6a = NOT_CHECKED, ou ningunha fonte ten valor (`NO_VALUE`) |

Esta táboa corrixe un solapamento de B-13, onde "V ≥ T_C nalgunha fonte" (INCOMPATIBLE) e "as fontes discrepan" (INCONCLUSIVE) podían aplicarse ao mesmo caso.

**Interacción con A5 [B-14]:** A5 compara a captura actual co listing de T-01. Unha diferenza só pode indicar un fallo da captura se se estableceu que o membro actual é temporalmente comparable con esa compilación, é dicir, se A6b = `COMPATIBLE`.

| A5 | A6b | Contribución a F1-01a |
|---|---|---|
| FAIL | `COMPATIBLE` | **REJECTED**. Sen ningunha indicación de cambio posterior, a diferenza impútase á captura ou á súa descodificación. Non se atribúe unha causa máis concreta |
| FAIL | `INCOMPATIBLE`, `INCONCLUSIVE` ou `NOT_CHECKED` | **INCOMPLETE**. Non se pode distinguir un fallo da captura dun cambio do membro despois de T-01. Rexístrase a combinación sen atribuír causa |
| PASS | calquera | Sen cambios: A5 PASS segue a regra de 26.7.3. Para `RETROSPECTIVELY_CONSISTENT` seguen sendo necesarias todas as condicións de 26.7.6 |
| PARTIAL / NOT_CHECKED | calquera | INCOMPLETE (sen cambios) |

#### 26.7.6 Condición de `RETROSPECTIVELY_CONSISTENT` [B-13]

Rexístrase `RETROSPECTIVELY_CONSISTENT` para CR-20261123-001 **só** se se cumpren á vez:
1. F1-01a = ACCEPTED;
2. A5 = PASS;
3. A6a = `STABLE` (sen cambios observados no intento válido);
4. A6b = `COMPATIBLE`.

En calquera outro caso, CR-20261123-001 segue `UNLINKED`.

**O que este estado non demostra (declárase cada vez que se rexistra):**
- non demostra que os bytes compilados en CR-20261123-001 sexan os bytes capturados agora. A5 compara texto despois de normalizar, e o obxecto non garda o fonte (21.11);
- non demostra que non houbese modificacións intermedias, nin modificacións seguidas dunha reversión ao contido orixinal, entre a compilación e a captura;
- non demostra que o metadato de cambio reflicta todas as modificacións posibles (INF, 26.1 D-F1-11).

#### 26.7.7 Resultado global de F1-01a

**Corrección de ambigüidade (B-12), actualizada en B-13:**
- **ACCEPTED:** A1, A3, A4 e A5 en PASS; A2 en PASS ou NOT_CHECKED; A6a en `STABLE` ou NOT_CHECKED. Indícase **explicitamente** que criterios quedaron sen comprobar e o grao de independencia de A2. A6b non condiciona a aceptación da captura: só afecta á vinculación (26.7.6). Unha ausencia de evidencia nunca se converte nun PASS.
- **REJECTED:** algún de A1, A3 ou A4 en FAIL; A2 en FAIL (só no escenario E1'); ou A5 en FAIL **con A6b = `COMPATIBLE`** **[B-14]**.
- **BLOCKED:** falla a creación do alias ou a consulta, ou A4 = BLOCKED (`UNSTABLE_SOURCE_OBSERVED`).
- **INCOMPLETE:** A3 ou A5 en NOT_CHECKED; A5 en PARTIAL; A2 en INCONCLUSIVE; ou A5 en FAIL con A6b = `INCOMPATIBLE`, `INCONCLUSIVE` ou `NOT_CHECKED` **[B-14]**. Non se acepta, e rexístrase que falta para decidir.

**Efecto:** F1-01a ACCEPTED crea `UnitVersionId(T01, captura F1-01)` co estado `CAPTURE_METHOD_UNVALIDATED`. Ese estado só se elimina se F1-01b dá PASS en C-1 e C-4 (26.4.5). **CR-20261123-001 segue `UNLINKED`**, salvo que se cumpra 26.7.6, que non é identidade.

### 26.8 Evidencias que se gardan (lista exacta)

1. Contexto da sesión ACS (26.2).
2. Saídas de P0, Q1, Q2 e Q3, ou os seus erros literais.
3. Saída da descrición de campos, do ficheiro e do membro desde 5250, nos pasos 4 e 8.
4. Texto exacto de `CREATE ALIAS` e Q4, e o seu resultado ou erro literal.
5. Exportacións das capturas 1 e 2 e de `CAPTST01`, cos seus H-HEXDUMP.
6. Script local de descodificación e hash (versión) e as súas saídas: H-SOURCE-BYTES, H-DECODED-TEXT e a lista de diagnósticos (`SRCSEQ_NOT_MONOTONIC`, `SRCSEQ_DUPLICATE`, `RRN_GAP`).
7. Listing de CR-20261123-001 como texto con hash (D-F1-05).
8. Visualización hexadecimal 5250 de `CAPTST01` (capturas de pantalla ou transcrición verificada por unha segunda persoa), coa correspondencia de columnas documentada (KB-5).
9. Táboa A1–A6b e resultado de F1-01a; táboa C-1 e C-4 e resultado de F1-01b.
10. Decisión sobre os obxectos creados (alias e membro).
11. **[B-13]** `CAPTST01_intended` co seu hash, rexistro do método de creación (26.4.1) e informe `CREATION_TRANSFORMED`.
12. **[B-13]** Rexistro de todos os intentos de captura (26.7.4), tamén os invalidados.
13. **[B-13]** Artefactos de A5 (26.7.3): marcadores, definición de columnas, liñas clasificadas, emparellamento e informe de diferenzas.
14. **[B-13]** Vectores de proba do script de hash e o seu resultado (26.5.1).

### 26.9 Condicións de detención e BLOCKED

- **Detención inmediata da ruta R-SQL-HEX:** erro ao crear o alias ou ao executar Q4. Consérvase o texto literal. Non se diagnostica nin se substitúe por outra ruta dentro de F1-01.
- **Repetir sen deter:** cambio da data de modificación durante a captura (paso 8). **[B-13]** Ata 3 intentos. Despois → BLOCKED (`UNSTABLE_SOURCE_OBSERVED`). Un FAIL de reproducibilidade sen cambio observado (R2) **non** se repite.
- **Non deteñen:** catálogos non dispoñibles (P0, Q2, Q3); quedan os criterios correspondentes en NOT_CHECKED e úsase a alternativa 5250 cando exista.
- **Deter antes de empezar:** se D-F1-04 non se confirma.

### 26.10 Accións da persoa que executa a proba

1. Confirmar D-F1-04: `SARTST` adecuada, e que se aceptan dous alias e o membro `CAPTST01`.
2. Confirmar que T01 non se editará durante F1-01.
3. Executar os pasos 1–8 e 11 de 26.6, rexistrando cada saída e erro literal.
4. Executar no 5250 as descricións de campos, ficheiro e membro e a visualización hexadecimal de `CAPTST01`, confirmando antes a sintaxe dos comandos no prompt do sistema (PV-LAB-CMD).
5. Gardar `CAPTST01_intended` antes de crear o membro, crear `CAPTST01` co contido de 26.4 e documentar o método segundo 26.4.1 **[B-13]**.
6. Gardar as evidencias de 26.8 nun cartafol da PoC con hashes.
7. Entregar as saídas para a avaliación de A1–A6 e de C-1/C-4. **A avaliación non se fai sobre resultados resumidos de memoria, senón sobre os ficheiros gardados.**

---

## Anexo B: cambios 6.8.1 → 6.8.1 rev. T-01

| # | Sección | Cambio |
|---|---|---|
| 1 | Cabeceira, 2, 16 | Laboratorio dispoñible; Fase 0 PARTIAL; seguinte paso actualizado |
| 2 | 21 (nova) | Resultado real de T-01: CE limitado a esa compilación; pendentes non bloqueantes |
| 3 | 22 (nova) | Identidades, nomes, estado dos fontes, PC-1 proposto con dous cambios xustificados (*SHOWSKP, *SECLVL), capacidades observables do oráculo |
| 4 | 23 (nova) | Matriz operativa dos 34 casos (57 membros + 2 DDS) |
| 5 | 24–25 (novas) | Plan da Fase 1, criterios de peche, decisións pendentes e F1-01 |
| 6 | 22.3 | Detectada a inconsistencia READ (4.2 fronte ao corpus) |
| 7 (B-7) | 21.3, 21.8, 21.9, 21.11 (nova) | Separación entre a identidade da captura actual e a versión compilada en CR-20261123-001; estados `ESTABLISHED_BY_PROTOCOL` / `RETROSPECTIVELY_CONSISTENT` / `UNLINKED`; CR-20261123-001 = `UNLINKED`; evidencia retrospectiva posible e o seu límite |
| 8 (B-8) | 22.1.1 (nova) | Semántica de `HEX(SRCDTA)`: R1 fronte a hexadecimal fronte a imaxe do rexistro; propiedades C-1..C-5 (PV); condicións de aceptación do método; estado `CAPTURE_METHOD_UNVALIDATED` |
| 9 (B-9) | 22.4 | PC-1 en tres capas (observado / decidido / PV-LAB-CMD) e clase de efecto COMP / LIST / ART por opción |
| 10 (B-10) | 22.1, 24.3 paso 8 | SourceCapture, `compiled_version_link`, identidade de controis e variantes, relación `CONTROL_OF`, dependencias que referencia cada CompileRun, `PARTIALLY_LINKED` / `DEPENDENCY_UNLINKED` |
| 11 (B-11) | 25.1, 25.2, 25.3 (nova) | F1-01 reformulada (non liga CR-20261123-001); criterio de aceptación A1–A6 con resultados ACCEPTED / REJECTED / BLOCKED; novas D-F1-09..11 |
| 12 (B-12) | 25.1, 25.2 (nota), 26 (nova) | Preparación definitiva de F1-01: decisións D-F1-01/02/04/09/10/11 revisadas; consulta Q4 con lonxitude e hex de SRCSEQ/SRCDAT (diagnóstico, non imaxe do rexistro); P0 para confirmar columnas dos catálogos; orde só por RRN (SRCSEQ non é chave); F1-01b para C-1/C-4; catro hashes separados; A1–A6 con estados PASS/FAIL/NOT_CHECKED/BLOCKED e corrección de dúas ambigüidades (A5 definido como comparación co listing; A3/A5 NOT_CHECKED → INCOMPLETE); evidencias, detención e accións |
| 13 (B-13) | Só a 26 (marcas **[B-13]** no texto) | Corrección localizada antes de executar F1-01. **Parágrafos modificados:** introdución da 26 (viñetas 2 e 3). **Táboas modificadas:** 26.1 (filas D-F1-09 e D-F1-11); 26.3 (filas P0, Q2 e Q3; nova fila Q2b); 26.4 (filas do contido pretendido, eliminadas as filas "Bytes de referencia", "C-1" e "C-4", que pasan a 26.4.3–26.4.5; filas "Alcance" e "Limitación"); 26.5 (fila H-SOURCE-BYTES); 26.6 (pasos 4, 8 e 11); 26.7 (lista de estados; filas A2, A4 e A5; A6 dividida en A6a e A6b; resultado global reescrito como 26.7.7); 26.8 (elemento 8 e 9 modificados; 11–14 novos); 26.9 (viñeta "Repetir sen deter"); 26.10 (acción 5). **Subseccións novas:** 26.3.1 (verificación documental 7.4 de Q2/Q2b/Q3), 26.4.1–26.4.5 (método de creación, contido pretendido, bytes coñecidos KB-1..KB-5, bytes participantes, estados de C-1/C-4 con PARTIALLY_CHECKED), 26.5.1 (regras `HSB-FIXED-L` e `HSB-LENPREFIX-U32BE`, `PROVISIONAL_LENGTH_UNKNOWN`), 26.5.2 (só rótulo para a lista de conservación xa existente), 26.7.1 (rótulo da táboa), 26.7.2 (escenarios E1–E4 de A2), 26.7.3 (extracción e normalización de A5), 26.7.4 (intentos e límite de 3), 26.7.5 (A6a/A6b), 26.7.6 (condición de `RETROSPECTIVELY_CONSISTENT`). **Cambio de criterio derivado:** A5 FAIL con A6b `INCOMPATIBLE` → INCOMPLETE e non REJECTED, para non rexeitar unha captura por un cambio posterior á compilación non demostrado. **Sen cambios:** corpus, READ, GOLD-FULL v0.1.3, F1-02, seccións 1–25 |
| 14 (B-14) | Só a 26 (marcas **[B-14]**) | Axustes de precisión probatoria. **Táboas modificadas:** 26.1 (filas D-F1-10 e D-F1-11); 26.3 (fila Q3, nota); 26.3.1 (fila `SYSPARTITIONSTAT`: CD 7.1 + CD-R 7.4 + SF99704 Level 7; viñeta "Para A6"); 26.4 (nova fila "Interface de referencia" con `DSPPFM`; filas "Alcance dun PASS" e "Limitación"; parágrafo "Principio"); 26.4.5 (novas definicións de C-1 e C-4 como concordancia entre interfaces; nota final); 26.7.5 (A6b: fontes S1–S3 con prioridade de `LAST_SOURCE_UPDATE_TIMESTAMP`, condición de base temporal TB con marxe de 26 h, veredictos por fonte, nova táboa de estados que corrixe o solapamento INCOMPATIBLE/INCONCLUSIVE de B-13; parágrafo "Interacción con A5" substituído por táboa); 26.7.7 (viñetas REJECTED e INCOMPLETE). **Criterio:** A5 FAIL só contribúe a REJECTED con A6b `COMPATIBLE`; noutro caso → INCOMPLETE. A5 PASS e 26.7.6 sen cambios. **Sen cambios:** corpus, READ, GOLD-FULL v0.1.3, F1-02, seccións 1–25 |
| 15 (B-15) | Só a 26 (marcas **[B-15]**) | Revisión documental localizada. **Táboas modificadas:** 26.3 (fila Q3, nota); 26.3.1 (bloque novo despois da táboa: tres niveis documentado / dispoñible / semántica operativa para as catro columnas de `SYSPARTITIONSTAT`); 26.4.5 (viñeta C-4: comprobación empírica acoutada e PV sobre eliminados, reutilización de espazo, reorganización e orde do compilador); 26.7.5 (procedencia de T_C e de V por fonte, análise do reloxo común e da zona horaria, condicións CT-1..CT-4 que reformulan sen eliminala a regra de 26 h). **Clasificación:** as columnas de `SYSPARTITIONSTAT` seguen CD-R para 7.4 porque as referencias oficiais 7.4 non se puideron ler. **Sen cambios:** estados de F1-01 e T-01, criterios A1–A6b, C-1, corpus, READ, GOLD-FULL v0.1.3, F1-02, seccións 1–25 |

## Anexo A: cambios 6.8 → 6.8.1

| # | Sección | Problema | Corrección |
|---|---|---|---|
| 1 | 1, 5.5, 7.3, 8, 10, 11, 13 | Contradición 24 / 34 / 27 | 34 unidades; 27 avaliables (P + N + X); 7 A fóra da comparación; táboa de conxuntos en 5.5 |
| 2 | 5.4.1 (nova) | Os casos A non tiñan criterios de atribución | Pares mínimos, condicións 1–4, resultados ACCEPTED / REJECTED_ATTRIBUTED / REJECTED_UNATTRIBUTED / INCONCLUSIVE; detalle de A-03 e A-06; incorporación a GOLD-FULL antes da anotación |
| 3 | 5.6 | Regra de GP en fontes REJ demasiado aberta | Evidencia independente obrigatoria, rexión xustificada, EXHAUSTIVE prohibido en zonas potencialmente contaminadas, GU/NRT, estrato `SOURCE_REJECTED` |
| 4 | 7.2.1 (nova) | Reproducibilidade sen normalización rexistrada | Representación de comparación; clases de diferenza; `NONDETERMINISTIC` só tras `SEMANTIC_DIFF` en ambiente idéntico |
| 5 | 1, 4.2 | ASSIGN "salvo nun caso" contradicía as seis familias | ASSIGN só como sintaxe auxiliar; `OUTSIDE_SCOPE` |
| 6 | 4.1 | Hipóteses sen asociación explícita a casos | Táboa de asociación |
| 7 | 17–20 (novas) | Faltaba a preparación operativa | Auditoría, checklist da Fase 0, PASS/PARTIAL/BLOCKED, T-01, preguntas ao administrador |
| 8 | 13 | — | D-EXP-09, D-EXP-10, D-EXP-11 |
