# GOLD-FULL v0.1.3

| Campo | Valor |
|---|---|
| Proxecto | IBM i Application Intelligence |
| Documento | GOLD-FULL — modelo de golden, identidade de feitos, métricas e estado estrutural para a PoC de parsers RPG IV |
| Versión | 0.1.3 (revisión correctiva da 0.1.2) |
| Data | 2026-11-23 |
| Estado | **WORKING DOCUMENT — NOT VALIDATED** |
| Investigacións de orixe | 6.3.1, 6.5–6.5.1, 6.6.1–6.6.5, 6.7, 6.7.1–6.7.9; revisións correctivas v0.1 → v0.1.1 → v0.1.2 → v0.1.3 |
| Validación experimental | **Ningunha.** Ningún caso está executado; non hai laboratorio nin corpus compilado |

## 0. Advertencias de lectura

1. Non hai ningunha afirmación CE. Todos os casos da secc. 14 están pendentes.
2. **ADOPT** = decisión de deseño do modelo. Só describe un comportamento IBM cando cita unha fonte CD.
3. As regras **PROVISIONAL** e **PV** non producen afirmacións incondicionais: dan lugar a `UNDETERMINED`, slots GU, feitos sombra ou condicións explícitas (secc. 10).
4. Etiquetas:
   - **CD**: IBM, con release e fonte consultada.
   - **CD-R**: IBM segundo unha referencia achegada pola usuaria, sen cotexo propio.
   - **CD-F**: afirmación dun fabricante.
   - **CE**: non se usa.
   - **INF**: inferencia técnica.
   - **PV**: pendente.
   - **Proposta**: decisión de deseño.
5. Non se extrapola documentación de 7.1–7.3 a 7.4/7.5. Cando só hai unha fonte doutro release, a vixencia indícase como INF ou PV.
6. Os cambios respecto á v0.1 están no Anexo C; os cambios respecto á v0.1.1, no Anexo D; os cambios respecto á v0.1.2, no Anexo E.

---

## 1. Obxectivo e alcance

### 1.1 Obxectivo

GOLD-FULL define:
- a identidade dos feitos producidos pola ferramenta;
- a verdade de referencia (golden);
- o emparellamento entre feitos e golden, coas súas métricas;
- o estado estrutural RPG que condiciona a produción de feitos;
- a resolución e a contaminación semántica que limitan a avaliación.

É a base da PoC de comparación de parsers (6.7) e da guía de anotación.

### 1.2 Alcance (MVP)

| Dentro | Fóra |
|---|---|
| RPG IV fixed, free limitado por columnas e `**FREE`; ILE; IBM i 7.4 e 7.5 | RPG III / RPG/400 |
| Especificacións H, F, D, C, P e declaracións free equivalentes | Especificacións I e O como familias de feitos |
| `/COPY`, `/INCLUDE`, directivas condicionais | SQLRPGLE (V-SQL), `INCLUDE` de SQL |
| Opcodes da secc. 13.2 | Ciclo RPG e niveis de control como familias |
| Familias da secc. 13.3 | SELECT, MONITOR e CASxx como familias (si se seguen estruturalmente) |
| Coordenadas SBCS | DBCS (só se representa a imprecisión) |

---

## 2. Terminoloxía e modelo de identidade

### 2.1 Representacións do fonte (6.3.1)

| Símbolo | Definición |
|---|---|
| R0 | Captura bruta tal como a devolve o método de captura |
| **R1** | Bytes do fonte de cada rexistro (contido SRCDTA capturado), con SRCSEQ e SRCDAT como metadatos |
| **R2** | Texto descodificado de cada rexistro, baixo un contexto de descodificación (CCSID declarado, hipótese, conversor e versión) |
| R3 | Normalización opcional, non usada para identidade |

### 2.2 Identidades e posicións

| Concepto | Composición | Depende do parser? |
|---|---|---|
| **UnitId** | Identidade lóxica da unidade: enderezo de 6.2 (sistema, namespace ou ASP, biblioteca, ficheiro fonte e membro, ou ruta de stream file) | Non |
| **UnitVersionId** | H-SOURCE-BYTES: hash dos R1 da unidade | Non |
| **SourcePos** (identidade) | (UnitId, UnitVersionId, lista ordenada de segmentos (R, [B₀, B₁))), coordenadas **en bytes** de R1 | Non |
| Coordenadas derivadas de SourcePos | [C₀, C₁) en R2 co seu contexto de descodificación; [K₀, K₁) columnas RPG cando aplica | Non (dependen do contexto de descodificación, que se rexistra) |
| **UnitInstancePath** | Cadea de instancias de inclusión desde a raíz; cada instancia = (instancia pai, SourcePos da directiva, ordinal de expansión) | Non |
| **InstancePos** | (SourcePos, UnitInstancePath) | Non |
| **NodeLocator** | InstancePos **canónica** do nodo: intervalo despois de recortar trivia (brancos e comentarios nos extremos) | **Non** |
| Metadatos do nodo (non identidade) | Clase MSL, áncora, NodeId, adaptador e parser que o produciron | Si |
| **NodeId** | Identificador opaco local a unha AnalysisRun; mapea a (NodeLocator, metadatos) | Si; sen garantía fóra da execución |
| **SubjectLocator** | NodeLocator do suxeito dun feito | **Non** |

**Consecuencias:**
- A clase MSL e a áncora **non** forman parte da identidade. Se dous parsers clasifican de forma distinta un mesmo intervalo físico, o SubjectLocator é o mesmo. A discrepancia rexístrase como metadato e como diagnóstico `CLASS_DISAGREEMENT` (caso M-37).
- `FOI = (AnalysisRunId, FSK, SubjectLocator)` segue sendo coherente. Dous nodos de clases distintas co mesmo intervalo só darían dous FOI se tivesen FSK distintas (familias ou argumentos distintos). A familia xa determina que tipo de suxeito se espera.

### 2.3 Outros termos

| Termo | Definición | Orixe |
|---|---|---|
| Vista | Secuencia de texto entregada a un proceso (IN-ORIG, IN-EXP, vista do parser) | 6.7.1, 6.7.3 |
| G-BOUND | Golden de fronteiras de instrución e especificación | 6.7.1 |
| Token cabeza α | Opcode, palabra clave inicial ou primeiro token da instrución golden (definido na guía de G-BOUND) | 6.7.8 |
| cont(f) | Instrución golden cuxo token cabeza está **e só ela** en ℓ(f); se ningún, a única instrución golden que contén ℓ(f); se non, **indefinido** | 6.7.8 |
| RefExpr | Nome normalizado, cualificación escrita, clase esperada sintáctica e ámbito léxico | 6.7.3 |
| Entidade base | Entidade declarada que nomea unha referencia (`ds.a` → `ds.a`; `arr(i)` → `arr`) | 6.7.5 |

Os nomes RPG IV normalízanse a maiúsculas, porque RPG IV non distingue maiúsculas en nomes de variables (CD; 6.6).

### 2.4 Correspondencias

| Relación | Base | Estado |
|---|---|---|
| `CONTENT_IDENTICAL` | UnitVersionId igual | ADOPT |
| `SAME_LOGICAL_UNIT` | UnitId igual (ou liñaxe de 6.2) | ADOPT |
| `RENAMED_OR_MOVED_CANDIDATE` | UnitId distinto, contido igual ou similar | ADOPT (nunca identidade) |
| NodeCorrespondence: `IDENTICAL_UNIT`, `UNIQUE_CONTENT_MATCH` (só dentro de `SAME_LOGICAL_UNIT`), `MOVED`, `AMBIGUOUS`, `NONE` | — | PROVISIONAL |

---

## 3. Modelo de evidencias e FactProduction

### 3.1 Canles

Os feitos de canle `SOURCE` e os de canle `COMPILED_OBJECT` ou `CATALOG` son familias distintas. Cada canle só establece as afirmacións para as que é admisible (6.5.1).

### 3.2 FactProduction

| Campo | Contido |
|---|---|
| FOI | Secc. 4.2 |
| Proceso e versión | Extractor ou normalizador, regra, adaptador, parser, táboas de linguaxe |
| Valoración | E (ESTABLISHED), R (REFUTED), U (UNDETERMINED), C (CONFLICTING) |
| **Condición** | Conxunto de condicións das que depende a produción, en particular `SOURCE_VALIDITY` (secc. 10.1) e as ramas de compilación condicional. A observación dunha contradición estrutural **non** é unha condición: é un diagnóstico (secc. 10.1) |
| Observacións de atributos | Entradas con procedencia (secc. 4.4) |
| Procedencia | Nodos MSL, vista, cadea ata N0 |

### 3.3 Agregación por FOI

| V(f) | Estado agregado | cand(f) | admit_cons(f) |
|---|---|---|---|
| {E} | `ESTABLISHED` | Si | Si |
| {U} | `UNDETERMINED` | Non | — |
| {R} | `REFUTED` | Non | — |
| {E,U} | `CONFLICTING_PRODUCTIONS(E,U)` | Si | Non |
| {R,U} | `CONFLICTING_PRODUCTIONS(R,U)` | Non | — |
| {E,R}, {E,R,U} | `CONTRADICTORY_PRODUCTIONS` | Si | Non |
| Con C e E | `CONFLICTING_EVIDENCE` | Si | Non |
| Con C sen E | `CONFLICTING_EVIDENCE` | Non | — |

**Condición agregada dun FOI:**
- Considéranse só as producións E. Se algunha non depende dunha condición dada (p. ex. `SOURCE_VALIDITY`), o FOI non depende dela. Se todas dependen, o FOI depende da **máis débil** (orde: `EVIDENCED` > `ASSUMED`).
- Por esa razón, varias producións con condicións distintas non combinan as condicións: prevalece o soporte con menos supostos (regra P3 de 6.5.1).

### 3.4 Ausencia fronte a negación

| Situación | Significado |
|---|---|
| Non existe FOI | Non se afirma nada. **Non** é negación |
| FOI {R} | Afirmación negativa (require evidencia admisible) |
| FOI {U} | Declaración explícita de que non se pode determinar |

---

## 4. FSK, FOI, FactAttributes e FactCorrespondence

### 4.1 FSK

```
FSK = (familia, versión semántica, P),   P = (D, R)
```

- **D:** parte discriminante; **R:** parte residual (pode ser baleira).
- Sen posicións, sen suxeito e sen atributos secundarios.
- **Versión semántica** = versión do esquema da familia + versión do perfil de normalización. Forma parte da identidade da FSK.
- Os argumentos que nomean entidades son RefExpr; a resolución é unha relación separada (N8).

### 4.2 FOI

`FOI = (AnalysisRunId, FSK, SubjectLocator)`. Como o SubjectLocator non depende do parser (2.2), o FOI só depende do parser a través do valor da FSK.

### 4.3 FactCorrespondence

`SAME`, `SAME_MOVED`, `CHANGED`, `AMBIGUOUS`, `NONE` (PROVISIONAL). O renomeamento só se rexistra como `RENAMED_CANDIDATE`. Entre versións semánticas, só con táboa de migración.

### 4.4 FactAttributes e AttributeAssessment

**Entrada** (identificada pola súa InstancePos canónica):

| Estado | Significado |
|---|---|
| `KNOWN(valor)` | Observada e interpretada |
| `OPAQUE(motivo)` | Observada, sen valor interpretable |
| `ENTRY_FAILED(diagnóstico)` | Erro ao procesala |
| `ANONYMOUS(n)` | O produtor informa dunha cantidade sen posicións (só OccurrenceSet, 13.4) |

**Cobertura do atributo** (por produción): `COMPLETE`, `PARTIAL(intervalos non analizados)`, `NOT_SUPPORTED`, `NOT_ATTEMPTED`, `FAILED`.

**Agregación por FOI:**
- os intervalos analizados son a unión dos das producións;
- `COMPLETE` se a unión cobre o suxeito;
- valores distintos no mesmo intervalo → `ATTRIBUTE_CONFLICT`;
- unha produción `COMPLETE` contradita por unha entrada doutra → `ATTRIBUTE_CONFLICT(coverage_claim)`;
- cada entrada conserva a lista de (FactProduction, vista, intervalo na vista, cadea de mapas).

**Completitude derivada (USES e DEFINES):**

| Selectores | Completitude |
|---|---|
| Inclúe `WHOLE` | `FULL` |
| Só coñecidos, sen `WHOLE` | `PARTIAL` |
| Coñecidos + `OPAQUE`, sen `WHOLE` | `UNKNOWN_WITH_KNOWN_PART` |
| Só `OPAQUE` | `UNKNOWN` |

**AttributeAssessment:**

| Resultado | Condición | Erro? |
|---|---|---|
| `EXACT` | Igual ao golden | Non |
| `CONSERVATIVE` | Produción OPAQUE, golden concreto | Non |
| `WRONG` | Concreto ≠ concreto | Si |
| `UNVERIFIABLE_MORE_SPECIFIC` | Produción concreta, golden OPAQUE | Non avaliable |
| `MISSING_ENTRY` | (1) intervalo dentro da unión analizada; (2) sen `FAILED`/`ENTRY_FAILED` que o cubra; (3) aliñamento non ambiguo | Si |
| `EXTRA_ENTRY` | Entrada sen golden, golden marcado completo para o atributo | Si |
| `UNREVIEWED_ENTRY` | Entrada sen golden, golden non completo | Non |
| `OVERCLAIM` | Completitude máis forte ca a golden | Si |
| `CONFLICTED` | Entrada en `ATTRIBUTE_CONFLICT` | Diagnóstico |
| `NOT_EVALUABLE_ENTRY` | Intervalo non analizado ou aliñamento ambiguo | Non |
| `NOT_EVALUATED` | `NOT_SUPPORTED` / `NOT_ATTEMPTED` | Non |
| `EXTRACTION_FAILED` | `FAILED` / `ENTRY_FAILED` | Erro da ferramenta |

---

## 5. Coordenadas e procedencia

### 5.1 Posicións

- A identidade está **en bytes** (SourcePos, secc. 2.2). Os caracteres e as columnas son coordenadas derivadas, cada unha co seu contexto de descodificación.
- Columnas K: definidas en fixed e en limitado por columnas. En DBCS a relación B↔K é PV.
- **Imprecisión:** intervalo mínimo garantido + motivo (`DBCS_SHIFT`, `SUBSTITUTION`, `ADAPTER_TRANSFORM_NONINVERTIBLE`, `CONTINUATION_JOIN`) + sistema onde se perdeu. Nunca se fabrica unha coordenada exacta.
- **H-COORD-1** (PV): en SBCS, con CCSID coñecido e sen substitucións, B↔C é 1:1.

### 5.2 Mapas

| Mapa | Tipo |
|---|---|
| φ_V: vista do parser → X ∪ {SYNTH} | Función **só cando cada posición da vista ten unha orixe única**; se non, intervalo impreciso |
| ψ: X → InstancePos ∪ {SYNTH(causa)} | Función: cada rexistro expandido ten unha orixe |
| ψ ∘ φ_V | Función nas mesmas condicións ca φ_V |
| ρ: SourcePos → {InstancePos} | **Relación 1:N** |

### 5.3 Aliñamento

| Situación | Resultado |
|---|---|
| Observación con instancia | ψ ∘ φ_V → InstancePos (ou intervalo impreciso) |
| Observación sen instancia | ρ: N = 1 → única; N > 1 → instancia do SubjectLocator; se o suxeito tampouco ten instancia → `ALIGNMENT_AMBIGUOUS` |
| Contextos de descodificación distintos | Aliñamento por bytes; se faltan → `ALIGNMENT_AMBIGUOUS` |
| Intervalo impreciso que solapa varias entradas | `ALIGNMENT_AMBIGUOUS` |

### 5.4 IN-ORIG e IN-EXP

| Modo | Contido |
|---|---|
| IN-ORIG | Texto orixinal da unidade principal e un resolvedor que serve as unidades incluídas tal como están |
| IN-EXP | Vista sintética propia (secc. 5.5) |

**Contrato de IN-EXP:**

| Requisito | Contrato |
|---|---|
| Instancias aniñadas e repetidas | Cada bloque expandido leva UnitInstancePath completa. Un membro incluído N veces dá N bloques con ids distintos |
| Orixe de cada rexistro | `ORIGINAL(InstancePos do rexistro completo, referencia aos R1)` ou `SYNTHETIC(clase, causa = SourcePos e instancia da directiva)`. Clases: `INSERTED_FREE`, `INSERTED_END_FREE`, `BLANKED_DIRECTIVE`, `BLANKED_INACTIVE` |
| Metadatos e secuencia | SRCSEQ e SRCDAT de cada rexistro orixinal; lonxitude orixinal; columnas 1–5 e 81+ en limitado, tal cal |
| Modo | Modo de cada unidade (principal e copias) e pila de modos no sidecar. Os marcadores `**FREE`/`**END-FREE` insírense segundo o Apéndice E (CD 7.2, Programmer's Guide; vixencia en 7.4/7.5 INF) e o equilibrio verifícase. O `**FREE` da liña 1 dunha copia consérvase como `ORIGINAL` (se un preprocesador IBM o conservaría é PV) |
| Mapas | ψ e φ_V publicados co fluxo; relación ρ dispoñible |
| Equivalencia co preprocesador ou compilador IBM | **Non se afirma.** H1 (equivalencia), H2 (aceptación de `**END-FREE` por candidato) e H3 (o branqueo non altera as liñas seguintes) son PV |

Os resultados de IN-ORIG e de IN-EXP non se mesturan.

---

## 6. GOLD-FULL: GP, GN, GU e EXHAUSTIVE

### 6.1 Obxectos

| Obxecto | Definición |
|---|---|
| GOLD-FULL | Golden do fonte completo: slots GP, GN e GU e rexións NRT. Leva un **GoldVersionId** e a versión semántica de cada familia contra a que se anotou |
| NRT | Rexións sen verdade de referencia; non se avalían |
| GOLD-COND | Derivado por execución (secc. 13.1) |
| Goldens de etapa | G-N2, G-N3, G-BOUND, G-MSL-min, G-FACT |

### 6.2 Slots

- **Identidade do slot:** (GoldVersionId, InstancePos canónica do contedor, familia@versión semántica, D).
- **Versións:** o golden fixa a versión semántica de cada familia. Un candidato só se compara con slots da mesma versión. Se a versión difire, `VERSION_MISMATCH`, e só se pode comparar mediante unha táboa de migración.
- **Capacidade:** GP = 1; GN e GU = ∞.
- As anotacións refírense a localizadores físicos, nunca a NodeId.

### 6.3 SourcePos e InstancePos nos slots

| Situación | Regra |
|---|---|
| Unidade con unha soa instancia na expansión analizada | InstancePos con UnitInstancePath trivial. Pódese anotar por SourcePos |
| Membro incluído varias veces | **InstancePos obrigatoria.** Cada instancia ten os seus propios slots. Non se colapsan: o contexto (ámbito léxico, compilación condicional, S6) pode diferir |
| Anotación cómoda dunha copia | A anotadora pode anotar unha vez por SourcePos co marcador `applies_to_all_instances` **só se** declara, por familia, que a verdade non depende do contexto. O validador expande a anotación a cada instancia. Familias con RefExpr (ámbito léxico) ou con dependencia de defines **non** admiten o marcador se as instancias están en contextos distintos |

### 6.4 Semántica

| Anotación | Afirmación | Saída correcta |
|---|---|---|
| GP(k, P) | Verdadeiro con P | E con P |
| GN(π) | Falso para toda clave que encaixa no patrón π | Non E |
| GU(k) | Non determinable co input | U |
| EXHAUSTIVE(c, fam) | Secc. 6.5 | — |
| CONFLICTED_SLOT(k) | Conflito de anotación sen adxudicar | Excluído |

GN e GU non están nunha relación de forza: GN di "sábese falso"; GU, "non se pode saber". Un GU explícito actúa como **excepción por especificidade** a un patrón GN amplo.

### 6.5 EXHAUSTIVE: universo finito

**Significado:** EXHAUSTIVE(c, fam) é unha **afirmación da anotadora**: "para o contedor c e a familia fam, todas as claves verdadeiras están anotadas como GP, GU ou CONFLICTED_SLOT".

**Condicións para marcalo:**
- c está enteiro dentro do subconxunto MVP;
- sen solapamento con NRT;
- sen rexións opacas que impidan á anotadora enumerar;
- a anotadora enumerou de forma explícita (rexistrado no fluxo de dobre anotación).

Se algunha falla, o validador **rexeita** a marca (I10).

**Universo avaliado:**
```
K_ann(c,fam) = claves anotadas: GP ∪ GU ∪ CONFLICTED_SLOT ∪ claves de GN totalmente instanciados
K_obs(c,fam) = claves (c, fam, D) dos candidatos de TODOS os produtores avaliados na mesma execución de comparación
claves(c,fam) = K_ann ∪ K_obs           (finito)
GN_implícito(c,fam) = K_obs − K_ann     (materializado só para claves observadas)
```

- Unha clave **non observada** non xera ningún GN implícito nin entra en ningunha métrica. A afirmación de completitude da anotadora mantense, pero a avaliación só a instancia onde hai un candidato que a contradí.
- GP, GU e CONFLICTED_SLOT nunca reciben GN implícito.
- K_obs úsase para coherencia de informes entre parsers. As métricas de cada parser calcúlanse só sobre os seus propios candidatos.
- **Contido exacto de K_obs:** claves (InstancePos canónica do contedor, familia@versión semántica, D) dos candidatos con `cand(f)` (polo menos unha produción E), **incluídos** os non admitidos en M_cons, de contedores marcados `EXHAUSTIVE`. Os candidatos con `BOUNDARY_ERROR` non teñen contedor e non achegan claves. Os FOI {U}, {R} e {R,U} non achegan claves.

**Reproducibilidade (v0.1.2).** K_obs pertence a unha **ComparisonRun**, non a unha AnalysisRun. Para reproducilo rexístrase:

| Metadato | Contido |
|---|---|
| ComparisonRunId | Identificador da execución de comparación |
| GoldVersionId | Versión do golden contra a que se compara |
| Versións semánticas | familia@versión e versión do perfil de normalización usadas por familia |
| Produtores | Lista ordenada de (ProducerId, parser + versión + hash do artefacto, adaptador + versión, regras de extracción e normalización + versións, modo de entrada IN-ORIG/IN-EXP) |
| AnalysisRunIds | Unha por produtor e unidade, ligada á ComparisonRun |
| Corpus | Versión do corpus e lista de unidades (UnitId, UnitVersionId) |
| Regras de emparellamento | Versión das regras de arestas e de cont(f) |
| K_obs materializado | Conxunto por (contedor, familia) e hash do conxunto |

**Parser illado fronte a comparación múltiple.** Unha avaliación illada é unha ComparisonRun cun só produtor: K_obs contén só as súas claves.

**Proposición (INF formal):** as métricas dun produtor non dependen dos outros produtores da mesma ComparisonRun.
- Un candidato só pode ser `FP_UNSLOTTED` pola súa propia clave, que está en K_obs sempre que o produtor está presente.
- O rexeitamento de GN só usa GN explícitos.
- O resto de etiquetas depende só de GP, GN e GU explícitos.

Polo tanto, engadir ou quitar produtores só cambia os **informes** de K_obs e de GN implícitos, non P, R nin FP de ningún produtor. Caso de proba: G-19.
- **O rexeitamento de GN (secc. 7.5) calcúlase só sobre GN explícitos.** Os implícitos non entran nese denominador, para non depender do conxunto de produtores.

### 6.6 Precedencia e validador

| Combinación | Resultado | Regra |
|---|---|---|
| GP(k,P) + GN(π), (k,P) ∈ π | Rexeitar | I1 |
| GP + GN co mesmo contedor e valores disxuntos | Válido | I2 |
| Dous GP co mesmo (instancia contedor, familia, D) | Rexeitar | I3 |
| GP(k) + GU(k) | Rexeitar | I4 |
| GN amplo + GU(k) dentro | Válido; GU como excepción | I5 |
| Incoherencia entre familias | `CONFLICTED_SLOT` | I6 |
| Desacordo entre anotadoras | `CONFLICTED_SLOT` | I7 |
| EXHAUSTIVE + GU interno | Válido | I8 |
| GU(k) + GN instanciado en k | Rexeitar | I9 |
| EXHAUSTIVE sen as condicións de 6.5 | Rexeitar a marca | I10 |
| `applies_to_all_instances` en familia dependente de contexto con instancias en contextos distintos | Rexeitar o marcador | I11 |

```
para cada GN π:
   para cada GP(k,P): se encaixa(π,k,P)            → REXEITAR(I1)
   para cada GU(k):   se π instancia exactamente k → REXEITAR(I9)
                      se encaixa(π,k)              → π.excepcións += k
   para cada GN π' ≠ π: se π ⊆ π'                  → AVISO(redundancia)
para cada (instancia contedor, familia, D): se |GP| > 1 → REXEITAR(I3)
para cada EXHAUSTIVE: comprobar condicións 6.5      → se non, REXEITAR(I10)
para cada applies_to_all_instances: comprobar contextos → se non, REXEITAR(I11)
```

---

## 7. Emparellamento e métricas

### 7.1 Arestas

| Aresta | Condición (mesma familia@versión) |
|---|---|
| EXACT | cont(f) = c(g); SubjectLocator(f) = NodeLocator(g) (canónicos); D(f) = D(g); R(f) = R(g) |
| LOC | cont(f) = c(g); localizadores distintos; D e R iguais |
| ARG | cont(f) = c(g); D igual; R distinto |
| — | cont(f) indefinido → `BOUNDARY_ERROR` |

As familias con R baleira (USES, DEFINES) non teñen ARG.

### 7.2 Bosque de estrelas (INF formal)

Se o golden satisfai I3 e a unicidade de D:
1. toda aresta require cont(f) = c(g), e cont(f) é único ou indefinido;
2. toda aresta require D(f) = D(g);
3. hai como moito un GP por (contedor, familia, D).

Por tanto, cada candidato ten como moito unha aresta a un GP.

### 7.3 Emparellamento métrico (alternativa A)

- Só participan EXACT e LOC.
- M_cons admite candidatos con `admit_cons`; M_any, todos os candidatos sen sinalizador de erro.
- En cada estrela: un EXACT se existe; se non, un LOC (desempate canónico; contas invariantes; `label_ambiguity`).
- **Diagnóstico ARG:** un GP sen E/L con ≥ 1 ARG → slot `SUBSTITUTED`; un ARG `SUBSTITUTION`; o resto `FP_EXCESS`.

### 7.4 Clasificación

**Sinalizadores de diagnóstico** (ortogonais):

| Sinalizador | Condición |
|---|---|
| `BOUNDARY_ERROR` | cont(f) indefinido |
| `GN_VIOLATION` | Encaixa nun GN explícito ou implícito (con cont(f) indefinido, avalíase para cada instrución cuxa cabeza contén ℓ(f)) |
| `GU_VIOLATION` | Establece unha clave GU |
| `SUBSTITUTION` | ARG elixido para un GP sen E/L |
| `FP_EXCESS` | Aresta só a un slot ocupado |
| `FP_UNSLOTTED` | Sen aresta, contedor EXHAUSTIVE (é unha `GN_VIOLATION` implícita) |
| `CONFLICT` / `CONTRADICTORY` | Estado agregado non puro ({E,U} / {E,R}…). Non confundir co diagnóstico estrutural `STRUCTURE_CONTRADICTION_OBSERVED` (10.1) |
| `CLASS_DISAGREEMENT` | Clase MSL distinta da do golden G-MSL-min para o mesmo localizador (non afecta a FSK) |

**Etiqueta métrica do candidato** (exclusiva, por solución):

| Etiqueta | Condición |
|---|---|
| `HIT` | Emparellado |
| `NOT_ADMITTED` | Só en M_cons: non admitido e sen sinalizador de erro |
| `FP` | `BOUNDARY_ERROR`, `GN_VIOLATION`, `GU_VIOLATION`, `SUBSTITUTION`, `FP_EXCESS` ou `FP_UNSLOTTED` |
| `UNREVIEWED` | Sen aresta, contedor non exhaustivo, sen sinalizador de erro |

Un candidato con `BOUNDARY_ERROR`, `GN_VIOLATION` ou `GU_VIOLATION` **non participa** no emparellamento e conta unha soa vez como FP. Todos os seus sinalizadores informanse.

**Slot GP:** `HIT`, `SUBSTITUTED`, `MISSED_UNDETERMINED` (FOI {U}), `MISSED_REFUTED` (FOI {R}) ou `MISSED_ABSENT`.

### 7.5 Métricas

**Denominador E** = número de FOI con `cand(f)`, é dicir, con polo menos unha produción E: {E}, {E,U}, {E,R}, {E,R,U} e combinacións con C que conteñan E. Inclúe os erros de fronteira, as violacións e os `UNREVIEWED`. **Non** inclúe FOI {U}, {R} nin {R,U}.

Para evitar confusión coa valoración U, o número de candidatos `UNREVIEWED` desígnase **N_UR**.

| Métrica | Fórmula | Uso |
|---|---|---|
| TP_cons, TP_any | GP `HIT` en M_cons / M_any | — |
| P_cons | TP_cons / E | Decisión |
| R_cons | TP_cons / \|GP\| | Decisión |
| P_any, R_any | TP_any / E; TP_any / \|GP\| | Diagnóstico |
| FP | Candidatos con etiqueta `FP` | — |
| FN_cons | \|GP\| − TP_cons | — |
| Rexeitamento de GN | 1 − (GN **explícitos** violados / \|GN explícitos\|) | — |
| Exactitude de GU | GU con FOI {U} / \|GU\| | — |
| Erro forte GU | GU establecidos / \|GU\| | — |
| Localización | HIT por EXACT / HIT | — |
| HIT_CLEAN / ATTR_ERROR / ATTR_UNRESOLVED | Secc. 8.2 | Decisión (atributos) |

- Denominador cero → "non definida".
- Os GU nunca entran no denominador do recall.
- Informe de diferenzas M_cons/M_any e `label_ambiguity`.
- Todas as métricas calcúlanse **por estrato de SOURCE_VALIDITY** (secc. 10.2).

### 7.6 Cotas con UNREVIEWED

**Universos:**
- UR = conxunto de candidatos `UNREVIEWED` (N_UR = |UR|). Os FOI {U} **non** están en UR, porque non son candidatos.
- UR_cons = UR ∩ {admit_cons}: só estes poden chegar a ser TP_cons tras a adxudicación.
- UR_any = UR.
- Grafo auxiliar G_aux: arestas `POTENTIAL` desde UR cara a (a) GP non emparellados na solución e (b) slots novos hipotéticos segundo A-SLOT. Capacidade 1 por slot.
- a = TP_cons, b = |GP|.

**Fórmulas (variante cons; a variante any é análoga, con UR_any e TP_any):**

| Cota | Fórmula |
|---|---|
| P_min | a / E |
| R_min | a / b |
| P_max | (a + M) / E, onde M = tamaño do emparellamento máximo de UR_cons en G_aux |
| R_max | max sobre os emparellamentos de UR_cons en G_aux de (a + x + y) / (b + y), onde x = U emparellados con GP existentes e y = U emparellados con slots novos |

**Razoamento (INF formal), baixo V1–V6 (6.7.4), A-SLOT e C-POT:**

1. **Invariancia de E.** A adxudicación só reetiqueta candidatos existentes: non crea nin elimina FOI. E non cambia.
2. **P_min é cota inferior.** Despois da adxudicación, P_cons = (a + k)/E con k ≥ 0, porque os HIT existentes non cambian (golden conxelado, V5).
3. **P_max é cota superior.** Cada U de UR_cons adxudicado como correcto e emparellado ocupa un slot de capacidade 1 (un GP existente non emparellado ou un slot novo). Baixo C-POT e A-SLOT, esas asignacións son arestas de G_aux e forman un emparellamento. Logo k ≤ M.
4. **P_max ≤ 1.** Os HIT de M_cons e os U de UR_cons son candidatos distintos (UR exclúe os emparellados), e todos están en E. Logo a + M ≤ E.
5. **R_min é cota inferior.** Tras a adxudicación, R = (a + k_e + k_n)/(b + k_n). Como a ≤ b, engadir k_e só aumenta o numerador, e engadir k_n ao numerador e ao denominador non reduce a razón. Logo R ≥ a/b.
6. **R_max é cota superior.** O valor real é un punto factible (k_e, k_n) dun emparellamento de G_aux, e R_max é o máximo sobre todos eles.
7. **R_max ≤ 1.** x ≤ b − a (GP non emparellados), polo que a + x ≤ b e a + x + y ≤ b + y.
8. **Cálculo de R_max.** f(x, y) = (a + x + y)/(b + y) crece en x e en y, e un intercambio dun slot novo por un existente aumenta f. Calcúlase como emparellamento de peso máximo con peso (N_UR + 1) para as arestas a GP existentes e 1 para as arestas a slots novos. En grafos pequenos pódese verificar por enumeración.
9. **E = 0.** P_min e P_max non están definidas. R_min = R_max = a/b = 0 se b > 0, porque sen candidatos UR = ∅. Se b = 0, R non está definida.

**Garantía:** as cotas son válidas **condicionalmente** a A-SLOT e C-POT (ambas PROVISIONAL). As decisións requiren N_UR = 0 nas familias decisivas.

---

## 8. Cobertura, abstención e clasificación

### 8.1 Coberturas

| Cobertura | Definición |
|---|---|
| Física | Todos os rexistros e bytes contabilizados; non mide precisión |
| Sintáctica | % de instrucións do subconxunto como nodos MSL tipados |
| De feitos | Secc. 7 |

### 8.2 Clasificación dun HIT

| Clase | Condición |
|---|---|
| `HIT_CLEAN` | Todos os atributos avaliables con cobertura agregada `COMPLETE` e todas as entradas `EXACT` ou `CONSERVATIVE` |
| `HIT_ATTR_ERROR` | Algún `WRONG`, `MISSING_ENTRY`, `EXTRA_ENTRY` ou `OVERCLAIM` |
| `HIT_ATTR_UNRESOLVED` | Sen erros, pero con `UNVERIFIABLE_MORE_SPECIFIC`, `CONFLICTED`, `NOT_EVALUABLE_ENTRY`, `NOT_EVALUATED`, `EXTRACTION_FAILED` ou `ALIGNMENT_AMBIGUOUS` |

### 8.3 Abstención

- As rexións non analizadas teñen un perfil de efectos **máximo por defecto** (6.6.2). As afirmacións cuxas dependencias o intersectan quedan `UNDETERMINED`.
- `UnsupportedNode` conserva os campos posicionais recoñecidos.

---

## 9. Estruturas RPG: S6, S6b e S11

### 9.1 Pilas

| Pila | Contido | Modificadores | Espazo |
|---|---|---|---|
| S6 | Pila única de marcos tipados: PROC, ON_EXIT, DS (aniñables), PR, PI, ENUM | Fixed: P-spec B/E; D-spec DS/PR/PI e terminación implícita (PV). Free: `DCL-PROC`/`END-PROC`, `DCL-DS`/`END-DS`, `DCL-PR`/`END-PR`, `DCL-PI`/`END-PI`, `DCL-ENUM`/`END-ENUM`, formas dunha liña, `ON-EXIT` | Declarativo |
| S6b | Subrutina aberta | BEGSR, ENDSR | Opcodes |
| S11 | Grupos de control; marcos tipados IF, DO_FAMILY, **FOR**, **FOR_EACH**, SELECT, CAS, MONITOR | Táboa 9.2 | Opcodes |

DS aniñadas: CD (What's New since 7.2). ENUM: posterior a 7.5 con PTF; dispoñibilidade en 7.4 PV.

### 9.2 Táboa S11

| Marco | Aperturas | Ramas | Peche específico | END (só fixed) |
|---|---|---|---|---|
| IF | IF, IFxx (+ ANDxx/ORxx) | ELSEIF, ELSE | ENDIF | Pecha |
| DO_FAMILY | DO, DOU, DOUxx, DOW, DOWxx | — | ENDDO | Pecha |
| FOR | FOR | — | ENDFOR | Pecha |
| **FOR_EACH** | FOR-EACH | — | ENDFOR (CD 7.4) | **PV (P-LAB-END) → `UNCERTAIN`** |
| SELECT | SELECT | WHEN, WHENxx, WHEN-IN, WHEN-IS, OTHER | ENDSL | Pecha |
| CAS | CASxx (só fixed) | CASxx | ENDCS | Pecha |
| MONITOR | MONITOR | ON-ERROR, ON-EXCP | ENDMON | **PV (P-LAB-END) → `UNCERTAIN`** |

**Fontes:**
- 7.4 (CD, Structured Programming Operations): aniñamento completo; un grupo non pode partirse entre cálculos de detalle, total e subrutina; profundidade 100; FOR-EACH péchase con ENDFOR; DOW/DOWxx procesan o grupo cero ou máis veces; DOU/DOUxx, unha ou máis; ELSEIF é a combinación de ELSE e IF.
- ENDyy con grupo distinto → erro de compilación (CD 7.1; vixencia INF).
- Lista de END: CD-R por release; verificado propio só 7.3 ("calquera operación estruturada") e RDi 9.6 (lista sen MONITOR).
- **Contradición:** en 7.4, MONITOR figura entre as operacións que delimitan un grupo estruturado cun ENDyy, pero non está na lista de END de RDi 9.6.
- FOR-EACH non figura na lista de END consultada.
- Se FOR-EACH ten forma fixed: **PV**. Se só ten forma free, END fixed só podería pechalo en fonte mixto limitado por columnas (caso RS-61).
- FOR-EACH: base en 7.5; en 7.3/7.4 cun PTF de compilación da segunda metade de 2020 (CD, What's New in 7.5). **Número de PTF: PV.** O recoñecemento é incondicional; a dispoñibilidade é un atributo do perfil de capacidades.
- WHEN-IN/WHEN-IS: posteriores a 7.5 con PTF (CD); en 7.4 PV.
- END en free: non aceptado (CD-R 7.5).
- CASxx sen forma free (CD 7.1; vixencia INF).

### 9.3 Transicións de S11

| Evento | Precondición | Resultado |
|---|---|---|
| Apertura coñecida | S11 RELIABLE | push |
| Rama coñecida | Cima do tipo correcto | Actualizar rama |
| Peche específico | Cima do tipo exacto | pop |
| Peche específico | Cima doutro tipo ou pila baleira | `TRANSITION_INVALID` → INVALID |
| END fixed | Cima IF, DO_FAMILY, FOR, SELECT ou CAS | pop |
| END fixed | Cima **FOR_EACH** ou **MONITOR** | **`UNCERTAIN`** (P-LAB-END); non se fai pop |
| END fixed | Pila baleira | `TRANSITION_INVALID` → INVALID |
| END free | S11 en **calquera** estado (RELIABLE baleira ou non, UNCERTAIN, INVALID) | `TRANSITION_INVALID(END_IN_FREE)` → INVALID (regra independente do contido da pila) |
| BEGSR, ENDSR | — | Secc. 10.3 |
| Opcode descoñecido | — | Secc. 9.4 (RELIABLE/UNCERTAIN → UNCERTAIN; INVALID → INVALID) |

Todo `TRANSITION_INVALID` emite ademais o diagnóstico `STRUCTURE_CONTRADICTION_OBSERVED` e activa `recovery_blocked` (secc. 10.1). O efecto depende só desta categoría, non do nome do motivo.

**END en free (decisión v0.1.3, opción A).** O antigo `INVALID_SYNTAX_FREE` pasa a ser un motivo de `TRANSITION_INVALID`: `TRANSITION_INVALID(END_IN_FREE)`. Polo tanto emite `STRUCTURE_CONTRADICTION_OBSERVED` e activa `recovery_blocked` para toda a vista, igual que calquera outra transición inválida.

Razóns:
1. A causa é igual de incerta. Un END en free (non aceptado segundo CD-R 7.5) pode deberse a un fonte inválido ou a un erro noso de clasificación fixed/free (N2/P3a). É a mesma incerteza de atribución que motivou o bloqueo en 10.1.
2. Se a clasificación de formato errou, as áncoras posteriores tamén poden estar mal recoñecidas. A opción B (invalidar só S11) suporía que o erro está limitado a S11, e non temos evidencia diso.
3. Así non se crean dúas clases de contradición cun tratamento distinto implícito no nome do diagnóstico.

**Diferenza coas outras transicións inválidas:** END_IN_FREE é unha regra sintáctica e non depende do contido da pila. Avalíase en **calquera** estado de S11:
- RELIABLE (baleira ou non) ou UNCERTAIN → INVALID;
- INVALID → segue INVALID (I-SM-1);
- en todos os casos emítese o diagnóstico e actívase o bloqueo.

As outras pilas (S6, S6b) **non** cambian de estado, pero quedan suxeitas ao bloqueo: as súas transicións ordinarias seguen aplicándose se están RELIABLE, e as súas recuperacións non.

### 9.4 Opcodes e elementos descoñecidos

| Clase | Efecto |
|---|---|
| `KNOWN_NONSTRUCTURAL` | Ningún |
| `KNOWN_STRUCTURAL_MVP` (IF/IFxx, ELSEIF, ELSE, ENDIF, DOW/DOWxx, ENDDO, BEGSR, ENDSR) | Transición e feitos |
| `KNOWN_STRUCTURAL_OUTSIDE_MVP` (SELECT…, CASxx, DO/DOU, FOR, FOR-EACH, MONITOR…) | Transición; `UnsupportedNode` estrutural |

| Elemento descoñecido | Pilas afectadas (aplicando a táboa de transicións seguinte) |
|---|---|
| Opcode descoñecido en cálculo | S11, S6b |
| Free `DCL-`/`END-` descoñecido | S6 |
| D/P-spec con entrada posicional non recoñecida | S6 |
| Tipo de especificación descoñecido (col. 6) | S6, S6b, S11 |
| Instrución que empeza por un nome con S6 `UNCERTAIN` | `UNDECIDED` → S6, S6b, S11 |

**Transición por elemento descoñecido (v0.1.2; inequívoca):**

| Estado da pila afectada | Resultado | Diagnóstico |
|---|---|---|
| RELIABLE | UNCERTAIN | `UNKNOWN_ELEMENT` |
| UNCERTAIN | UNCERTAIN | `UNKNOWN_ELEMENT` |
| INVALID | **INVALID** | `UNKNOWN_ELEMENT` (consérvase; non rebaixa o estado) |

**INVALID é absorbente** para esa pila no resto da vista da unidade: ningún elemento, transición nin áncora o cambia. Xustificación (INF formal): calquera recuperación necesita un punto de partida fiable non circular. Despois dunha contradición observada, ese punto non existe sen supor algo sobre a causa da contradición (fonte inválido ou erro da análise), e esa causa é descoñecida. Non se identificou ningún caso no que INVALID deba deixar de ser absorbente dentro da mesma vista. A absorción é **por pila**: INVALID en S11 non converte S6 nin S6b en INVALID.

### 9.5 Feitos bloqueados

| Pila non RELIABLE | Feitos `UNDETERMINED` |
|---|---|
| S11 | CONDITIONED_BY estruturado e rama máis interna |
| S6b | Áncora SUBR (metadato) → `UNKNOWN_ANCHOR` |
| S6 | Ámbito léxico de referencias seguintes (`UNKNOWN`), DECL, L-SEM |

Motivos: `STRUCTURE_UNCERTAIN` (UNCERTAIN), `STRUCTURE_INCONSISTENT` (INVALID).

---

## 10. Recuperación estrutural e SOURCE_VALIDITY

### 10.1 Contradición estrutural observada e SOURCE_VALIDITY

As regras IBM usadas para recuperar estado describen programas **válidos**. A v0.1.1 mesturaba dúas cousas distintas no valor `CONTRADICTED`: unha observación da propia ferramenta e unha afirmación sobre o fonte. A v0.1.2 sepáraas en tres conceptos.

**(a) Observación: `STRUCTURE_CONTRADICTION_OBSERVED`**

- Diagnóstico de orixe `TOOL`, emitido por cada `TRANSITION_INVALID`, sexa cal sexa o seu motivo (`GROUP_SPLIT_AT_BEGSR`, `GROUP_SPLIT_AT_ENDSR`, `END_IN_FREE`, peche de tipo incorrecto…).
- Rexistra: unidade e vista, localizador, pila, regra violada (p. ex. `GROUP_SPLIT_AT_BEGSR`), estado da pila e versións do proceso.
- Afirma **só** que a estrutura que a ferramenta recoñeceu é incompatible coa regra. **Non** afirma nada sobre a validez do fonte.

**(b) `SOURCE_VALIDITY`: validez sustentada por evidencia independente da nosa análise estrutural**

| Valor (por vista da unidade e AnalysisRun) | Condición |
|---|---|
| `EVIDENCED` | Existe un obxecto compilado con correspondencia **demostrada** coa versión exacta (UnitVersionId; dimensións D1–D5 da 6.3.1 consistentes) **e** a vista analizada reconstruíuse co contexto de compilación desa compilación. Exemplos (non exhaustivos): defines, RPGPPOPT, ficheiros de copia resoltos; o inventario pendente está a continuación. Se o contexto pertinente non se puido recuperar ou difire, a vista é `ASSUMED`, aínda que exista o obxecto |
| `ASSUMED` | Calquera outro caso |

**Inventario pendente do contexto de compilación (PV-19).** Elementos que haberá que verificar **por release** (7.4 e 7.5), en dúas cuestións separadas: (1) se inflúen na vista que analizamos; (2) se se poden recuperar do obxecto, do listing ou doutra fonte. Ningún se declara obrigatorio nin recuperable neste documento.

| Elemento | Por que podería importar (INF) |
|---|---|
| Comando e versión do compilador (CRTBNDRPG, CRTRPGMOD, CRTSQLRPGI…) e target release | Regras sintácticas e directivas dispoñibles |
| PTFs do compilador | Sintaxe dispoñible (p. ex. FOR-EACH en 7.4) |
| Opcións de compilación (p. ex. OPTION, TGTCCSID, DBGVIEW) | Interpretación do fonte e contido do listing |
| CCSID do fonte e conversión aplicada | Columnas e literais |
| Preprocesamento (RPGPPOPT e equivalentes) | Que vista se compilou |
| Defines (parámetro DEFINE, `/DEFINE` e condicións predefinidas) | Ramas activas |
| Resolución de copias (ficheiro, biblioteca, membro e versión de cada copia) | Contido incluído |
| Library list e current library na compilación | Resolución de copias e de ficheiros externos |
| Versións das descricións externas usadas | Campos e formatos implícitos |
| Outros que se descubran ao investigar PV-19 | — |

- `CONTRADICTED` **desaparece** como valor de SOURCE_VALIDITY. Un erro do analizador nunca se converte nun feito sobre o fonte.
- Unha evidencia independente de **invalidez** (p. ex. listing dunha compilación fallida da mesma versión e contexto) non está no MVP. Rexistraríase como observación propia, non como valor de SOURCE_VALIDITY (PV-18).

**(c) Atribución da contradición**

| Valor | Condición |
|---|---|
| `UNATTRIBUTED` | Por defecto (vista `ASSUMED`) |
| `ANALYSIS_ERROR_LIKELY` | Vista `EVIDENCED`: o fonte compilou neste contexto, polo que a contradición apunta á ferramenta ou á reconstrución da vista. É **probable**, non demostrado |
| `ADJUDICATED_TOOL_ERROR` / `ADJUDICATED_SOURCE_INVALID` | Só por adxudicación humana ou evidencia de laboratorio, con referencia á evidencia |

**(d) Efecto conservador: bloqueo de recuperacións**

- Desde a primeira `STRUCTURE_CONTRADICTION_OBSERVED` ata o fin da vista da unidade, `recovery_blocked(u) = true`: **ningunha** áncora (ADOPT nin PROVISIONAL) se aplica a **ningunha** pila. Isto vale sexa cal sexa a atribución, tamén para `ANALYSIS_ERROR_LIKELY`.
- Motivo: se a análise erra unha vez, as súas áncoras posteriores tamén poden estar mal situadas.
- SOURCE_VALIDITY non cambia polo bloqueo.

**Casos:**

| Situación | SOURCE_VALIDITY | Contradición | Atribución | Recuperacións |
|---|---|---|---|---|
| Corpus sen obxecto compilado | ASSUMED | — | — | Permitidas (condicionadas) |
| Obxecto compilado sen correspondencia demostrada | ASSUMED; diagnóstico `OBJECT_CORRESPONDENCE_UNPROVEN` | — | — | Permitidas (condicionadas) |
| Obxecto con correspondencia exacta e contexto de compilación reproducido | EVIDENCED | — | — | Permitidas (condicionadas) |
| Obxecto con correspondencia exacta, contexto non reproducido | ASSUMED; diagnóstico `COMPILE_CONTEXT_NOT_REPRODUCED` | — | — | Permitidas (condicionadas) |
| Transición inválida, vista ASSUMED | ASSUMED (sen cambio) | Observada | `UNATTRIBUTED` | Bloqueadas no resto da vista |
| Transición inválida, vista EVIDENCED | EVIDENCED (sen cambio) | Observada | `ANALYSIS_ERROR_LIKELY` | Bloqueadas no resto da vista |

**Efectos sobre os feitos:**
- A condición `SOURCE_VALIDITY` aplícase á **produción**, porque depende do estado estrutural no punto do suxeito. Agrégase ao FOI segundo 3.3.
- Unha produción derivada dunha recuperación leva a condición `SOURCE_VALIDITY ∈ {EVIDENCED, ASSUMED}`, e a súa valoración E é **condicional**.
- Os feitos que non dependen de ningunha pila non cambian tras unha contradición. Os dependentes seguen 9.5 e 10.4.

### 10.2 Estratificación das métricas

Non se agregan sen etiqueta resultados con condicións distintas.

| Estrato | Candidatos | Slots GP |
|---|---|---|
| `NOT_DEPENDENT` | FOI cuxa condición agregada non inclúe SOURCE_VALIDITY | GP cuxo contedor está nunha rexión que non requiriu recuperación baseada en validez |
| `DEPENDENT_EVIDENCED` | FOI dependentes con EVIDENCED | GP en rexións recuperadas en unidades EVIDENCED |
| `DEPENDENT_ASSUMED` | FOI dependentes con ASSUMED | GP en rexións recuperadas en unidades ASSUMED |

- A precisión calcúlase por estrato do candidato; o recall, por estrato do slot.
- Un emparellamento entre estratos distintos (raro) conta para a precisión no estrato do candidato e para o recall no do slot, e infórmase.
- Pódese dar unha cifra conxunta só como **diagnóstico** etiquetado `MIXED`.
- No corpus ILL todas as unidades son `ASSUMED`: hai dous estratos (`NOT_DEPENDENT` e `DEPENDENT_ASSUMED`).
- Os estratos dependen só de SOURCE_VALIDITY. As unidades cunha contradición observada infórmanse ademais cun contador por estrato (`units_with_structure_contradiction`), pero non forman un estrato propio: despois da contradición non hai recuperacións e, polo tanto, non hai novas producións `DEPENDENT_*`.
- **Consultas incondicionais:** só devolven `NOT_DEPENDENT`. Os `DEPENDENT_EVIDENCED` poden pedirse como "condicionais con evidencia".

### 10.3 Áncoras e estados en BEGSR e ENDSR

**Regra anticircular:** unha áncora non recupera unha pila se o seu recoñecemento depende dela. Os terminadores non recuperan a súa propia pila. Non hai recuperación retroactiva.

**Distinción clave:**
- `UNCERTAIN` significa sen información, pero sen contradición. É recuperable por áncora se `recovery_blocked(u) = false`.
- `INVALID` significa que a nosa lectura observou unha contradición estrutural nesa pila. É **absorbente** (9.4): ningunha áncora o recupera.

**S11 en BEGSR** (base: un grupo non pode partirse entre cálculos de detalle/total e de subrutina, CD 7.4):

| Estado de S11 antes de BEGSR | Resultado |
|---|---|
| RELIABLE e baleira | Sen cambio |
| RELIABLE e **non baleira** | Grupo partido → `TRANSITION_INVALID(GROUP_SPLIT_AT_BEGSR)`; S11 = INVALID; `STRUCTURE_CONTRADICTION_OBSERVED`; `recovery_blocked(u)`. **Non se borra a pila en silencio** |
| UNCERTAIN, `recovery_blocked(u) = false` | Recuperación: S11 := [] RELIABLE, coa condición SOURCE_VALIDITY |
| UNCERTAIN, `recovery_blocked(u) = true` | Segue UNCERTAIN |
| INVALID | Segue INVALID (absorbente) |

**S11 en ENDSR:**

| Estado de S11 antes de ENDSR | Resultado |
|---|---|
| RELIABLE e baleira | Sen cambio |
| RELIABLE e non baleira | `TRANSITION_INVALID(GROUP_SPLIT_AT_ENDSR)`; INVALID; `STRUCTURE_CONTRADICTION_OBSERVED`; `recovery_blocked(u)` |
| UNCERTAIN, non bloqueada | S11 := [] RELIABLE condicional |
| UNCERTAIN, bloqueada | Segue UNCERTAIN |
| INVALID | Segue INVALID (absorbente) |

**S6b** (non se recupera por BEGSR mentres P-LAB-NEST siga aberto):

| Evento | Estado de S6b | Resultado |
|---|---|---|
| BEGSR | RELIABLE e baleira | push(SR) |
| BEGSR | RELIABLE con SR aberta (aniñamento) | Regra descoñecida → UNCERTAIN; diagnóstico `NESTED_BEGSR_RULE_PENDING` |
| BEGSR | UNCERTAIN | Segue UNCERTAIN (non hai recuperación) |
| BEGSR | INVALID | Segue INVALID |
| ENDSR | RELIABLE [SR] | pop |
| ENDSR | RELIABLE baleira | `TRANSITION_INVALID`; INVALID; `STRUCTURE_CONTRADICTION_OBSERVED`; `recovery_blocked(u)` |
| ENDSR | UNCERTAIN / INVALID | Sen cambio (ENDSR é terminador da súa pila) |

**Áncoras de procedemento** (PROVISIONAL: orde do subprocedemento CD 7.1, vixencia INF; peche de bloques free antes de `DCL-PROC` sen documentar):

| Áncora | S11 | S6b | S6 | Estado |
|---|---|---|---|---|
| P-spec B (posicional) | := [] | := [] | := [PROC] | PROVISIONAL → feitos sombra |
| `DCL-PROC` (require S5a fiable) | := [] | := [] | := [PROC] | PROVISIONAL → sombra |
| P-spec E / `END-PROC` | := [] | := [] | Non (terminador de S6) | PROVISIONAL → sombra |

As áncoras de procedemento tampouco se aplican con `recovery_blocked(u) = true`, nin sobre unha pila INVALID.

### 10.4 Consecuencias

| Situación | Feitos dependentes |
|---|---|
| UNCERTAIN | `UNDETERMINED` (`STRUCTURE_UNCERTAIN`) |
| INVALID (absorbente) | `UNDETERMINED` (`STRUCTURE_INCONSISTENT`) ata o fin da vista |
| UNCERTAIN con recuperacións bloqueadas | `UNDETERMINED` (`STRUCTURE_UNCERTAIN`, `RECOVERY_BLOCKED`) ata o fin da vista |
| Recuperada por áncora ADOPT | E condicional (SOURCE_VALIDITY); estrato DEPENDENT_* |
| Recuperada por áncora PROVISIONAL | `UNDETERMINED` (`RECOVERY_RULE_PENDING(regra)`) + feitos sombra |
| Sen áncora ata o fin | `UNDETERMINED`; rexión informada |

### 10.5 Máquina de estados

```
estado(X) ∈ {RELIABLE, UNCERTAIN, INVALID}       para X ∈ {S6, S6b, S11}
validity(v) ∈ {EVIDENCED, ASSUMED}               (non cambia durante a análise)
recovery_blocked(v) ∈ {false, true}              (inicial false; nunca volve a false)

instrución i:
  esp = espazo(i)
  se esp ∈ {descoñecido, UNDECIDED} ou elemento(i) descoñecido:
        para cada pila X afectada segundo 9.4:
            se estado(X) ∈ {RELIABLE, UNCERTAIN}: estado(X) := UNCERTAIN
            # INVALID permanece INVALID
            emitir UNKNOWN_ELEMENT
  senón para cada pila X que modifica i:
        se estado(X) = RELIABLE:
            aplicar transición (9.3 / 10.3)
            se TRANSITION_INVALID:
                estado(X) := INVALID
                emitir STRUCTURE_CONTRADICTION_OBSERVED(atribución segundo validity(v))
                recovery_blocked(v) := true
        # UNCERTAIN / INVALID: non se aplican transicións dependentes do contido da pila
  se i viola unha regra sintáctica independente da pila (p. ex. END en free):
        estado(S11) := INVALID          # desde RELIABLE, UNCERTAIN ou INVALID
        emitir STRUCTURE_CONTRADICTION_OBSERVED(TRANSITION_INVALID(END_IN_FREE))
        recovery_blocked(v) := true
  se i é áncora para X, sen dependencia de X (10.3):
        se estado(X) = UNCERTAIN e non recovery_blocked(v):
            ADOPT       → X := valor da regra; RELIABLE; condición SOURCE_VALIDITY = validity(v)
            PROVISIONAL → non reiniciar; feitos sombra
        # estado(X) = INVALID ou recovery_blocked(v): ningún efecto
  producir só feitos cuxas pilas de dependencia están RELIABLE
```

**Invariantes:**
- I-SM-1: INVALID nunca sae de INVALID.
- I-SM-2: `recovery_blocked` nunca volve a false dentro da vista.
- I-SM-3: `validity` non a modifica ningún evento estrutural.
- I-SM-4: todo `TRANSITION_INVALID`, sexa cal sexa o motivo, emite `STRUCTURE_CONTRADICTION_OBSERVED` e deixa `recovery_blocked = true`.

---

## 11. Resolución de símbolos e dependencias

### 11.1 Ámbito

| Regra | Estado |
|---|---|
| Local prevalece sobre global no subprocedemento | CD-R 7.4/7.5; verificado propio 7.2 |
| Subrutinas e etiquetas só coñecidas no seu procedemento | CD-R 7.4/7.5; verificado 7.2 |
| Campos de especificacións de E/S sempre globais | CD-R 7.4/7.5; verificado 7.2 |
| KLIST/PLIST globais usan campos globais; locais, o local se existe | CD-R 7.4/7.5; verificado 7.1 |
| Dependencia da orde das declaracións | PV (P-DOC-SCOPE, P-LAB-ORDER) |

### 11.2 Contexto de referencia (RC)

Inclúe:
1. localizador da referencia;
2. nome escrito e normalizado e cualificación;
3. clase esperada;
4. cadea de ámbitos;
5. contexto especial (E/S; KLIST/PLIST global ou local);
6. Cand(RC), con localizadores e FSK de DECL;
7. versión das regras de visibilidade;
8. posición relativa ás declaracións;
9. Res(RC) e o seu estado;
10. tipos de contaminación.

### 11.3 Candidatas e resolución

Res(RC) ∈ {`UNIQUE(d)`, `AMBIGUOUS(D, motivo)`, `NONE`, `UNKNOWN(motivo)`}. Motivos de AMBIGUOUS: `RULE_GAP`, `IMPLICIT_EXTERNAL_CANDIDATES`, `MULTIPLE_VISIBLE`. Forma: `FINITE_SET` ou `OPEN_WITH_CANDIDATES`.

### 11.4 Orde das declaracións

- `order_hypothesis` é só un metadato (`LIKE_FORWARD_REPORTED`, `EXTERNAL_DERIVED_MUST_PRECEDE_REPORTED`; fonte secundaria: RPG400-L, decembro de 2025) e **nunca autoriza unha resolución**.
- Se unha candidata, ou unha aresta de dependencia necesaria, apunta a unha declaración textualmente posterior → `UNKNOWN(order_rule_pending)`. Os slots dependentes son **GU** (`ORDER_RULE_PENDING`).
- Os resultados de P-LAB-ORDER non se extrapolan entre clases nin releases.

---

## 12. Contaminación e consumes

### 12.1 Clases de diferenza

| Clase | Exemplos | Efecto |
|---|---|---|
| RESOLUTION | Nome, clase, ámbito, presenza, QUALIFIED, TEMPLATE, LIKEFILE, EXPORT/IMPORT, PREFIX, destino de LIKEDS/LIKEREC/EXTNAME | Candidatas |
| SHAPE | DIM, LIKE, tipo, lonxitude, OVERLAY, POS | Selectores e forma |
| VALUE | INZ, CONST | Familias de valor (ningunha no MVP) |
| SYNTACTIC_ONLY | Maiúsculas, orde, formato, comentarios | Ningún |

### 12.2 Propagación

| Dependencia | Tipo | Destino |
|---|---|---|
| LIKE(x) | SHAPE | d |
| LIKEDS(ds) | RESOLUTION (`d.*`) + SHAPE | `d.*` / d |
| LIKEREC, EXTNAME | RESOLUTION (subcampos; globais se non QUALIFIED) + SHAPE | Subcampos implícitos |
| PREFIX | RESOLUTION | Nomes implícitos |
| DIM(c), LEN(c), OVERLAY, POS | SHAPE | d |
| INZ(c), CONST | VALUE | d |
| Constante en EXTPGM/EXTPROC | Ningún sobre a FSK | — |

Cálculo de punto fixo sobre o grafo de dependencias declarativas.

### 12.3 Regras

1. Declaración contaminada: está nunha rexión diverxente, difire da golden, falta ou sobra.
2. Referencia contaminada: Cand distinto, ou algunha declaración de Cand contaminada co tipo relevante.
3. **consumes** por ficha. Só quedan non avaliables os slots cuxa contaminación intersecta consumes.
4. Homónimos independentes e locais que ocultan globais contaminadas non se contaminan. As excepcións IBM codifícanse en Cand.
5. Un `AMBIGUOUS` igual nos dous lados non é contaminación: o golden márcao como GU.

---

## 13. Avaliación e límites do MVP

### 13.1 Avaliacións e resincronización

| Avaliación | Golden | Exclusións |
|---|---|---|
| E-COND | GOLD-COND | Slots sen resincronización no nivel da súa ficha |
| E-INT | GOLD-FULL sen NRT | Ningunha; atribución á primeira etapa que difire |

| Nivel | Estado |
|---|---|
| L-LEX | S1 orixe, S2 modo, S3 sección, S4a–d léxico, S10a detección da sección de datos |
| L-PRE | + S5a/b, S6, S7, S8, S9 |
| L-SYN | + S11, S6b |
| L-SEM | + S12 declaracións, S13 opcións de control e `/SET`, S10b interpretación da sección de datos |

A resincronización faise nunha fronteira de G-BOUND con confirmación non circular. Un slot é avaliable se o nivel da súa ficha está resincronizado.

### 13.2 Opcodes

CHAIN, READE, READ, SETLL, WRITE, UPDATE, EVAL, IF, ELSEIF, ELSE, ENDIF, DOW, ENDDO, SETON, SETOFF, EXSR, BEGSR, ENDSR, CALLP, CALL, PLIST, PARM, CALLB, RETURN.

- Celas PV: completar desde a táboa de opcodes 7.4/7.5 antes de avaliar SETS_INDICATOR, IO_OPERATION e LOCK_RULE.
- CHAIN (CD 7.2; vixencia INF): NR en 71–72, ER en 73–74, 75–76 en branco; en ficheiros de entrada non hai bloqueo e non se admite o extensor; en ficheiros de actualización hai bloqueo salvo co extensor N.

### 13.3 Fichas

| Familia | Suxeito | Card. | D | R | Atributos | consumes | Nivel |
|---|---|---|---|---|---|---|---|
| DECL.SYMBOL | Declaración | 1 | — | Nome, clase, tipo escrito, palabras clave en bruto, ámbito | — | — | L-PRE/L-SYN |
| DECL.FILE | F-spec / `dcl-f` | 1 | — | Nome, uso (DEFAULTED), deseño, chave, dispositivo, EXTFILE/EXTMBR | — | — | L-SYN |
| ASSIGN | Instrución | 1 | — | Destino (entidade base), expresión, semántica | Selectores do destino | RESOLUTION, SHAPE | L-SYN |
| DEFINES | Instrución | n | Entidade base | — | SelectorSet, completitude | RESOLUTION, SHAPE | L-SYN |
| USES | Instrución | n | Entidade base | — | SelectorSet | RESOLUTION, SHAPE | L-SYN |
| CALL_SITE (instrución) | Instrución | 1 | — | Mecanismo, forma, destino escrito, determinabilidade, momentos | — | RESOLUTION | L-SYN |
| CALL_SITE (expresión) | Instrución | n | Destino escrito + argumentos canónicos | Mecanismo, forma, determinabilidade, momentos | OccurrenceSet (13.4) | RESOLUTION | L-SYN |
| IO_OPERATION | Instrución | 1 | — | Tipo, destino, argumento de busca, extensores | — | RESOLUTION | L-SYN |
| LOCK_EXPRESSION | Instrución de E/S | 1 | — | EXPLICIT_NO_LOCK / NONE_EXPRESSED | — | — | L-SYN |
| LOCK_RULE | Instrución de E/S | 1 | — | Función condicional do uso | — | — | L-SYN |
| RECORD_LOCK_INTENT | Instrución de E/S | 1 | — | LOCK / NO_LOCK / UNKNOWN | — | RESOLUTION | L-SEM |
| SETS_INDICATOR | Instrución | n | (indicador, papel) | Efecto | — | — | L-SYN |
| CONDITIONED_BY | Instrución | ≤ 2 | Orixe (FIXED / STRUCTURED) | Papel e posición na cadea | Ver a continuación | — | L-SYN |
| INCLUDE_DIRECTIVE | Rexistro da directiva | 1 | — | Tipo, destino escrito, decisión L3 | — | — | L-PRE |

**Exclusións:**
- DEFINES: indicadores; definicións implícitas por E/S.
- USES: indicadores condicionantes das cols. 9–11.
- CONDITIONED_BY: DOU (→ LOOP_CONTROL, futura); SELECT, MONITOR e CASxx.

**CONDITIONED_BY: catro niveis de información** (corrección v0.1.1):

| Nivel | Contido | No MVP? |
|---|---|---|
| (a) Predicado local escrito | Texto canónico da condición da propia rama (ningún para ELSE) | Si |
| (b) Rexistro de avaliación da cadea | Lista ordenada dos predicados da cadea IF/ELSEIF ata a rama, co valor requirido de cada un: FALSE para os anteriores, TRUE para o propio. Cada predicado avalíase **no seu momento** (secuencialmente; ELSEIF = ELSE + IF, CD 7.4) | **Si** |
| (c) Condición necesaria / suficiente | Necesaria para a instrución: cada elemento do rexistro (b). Suficiente para a entrada na rama: o rexistro completo (b), dado que o control chega á proba do IF | Si (derivada de (b)) |
| (d) Condición efectiva como fórmula sobre **un único estado** | Require analizar efectos laterais dos predicados (chamadas, BIF con efectos) e valores entre avaliacións | **Non.** `effective_state_condition = NOT_REPRESENTED` |

**Atributos de CONDITIONED_BY:** `local_predicate`, `chain_record` (lista de pares (predicado, valor requirido), con procedencia), `necessary_for_subject`, `sufficient_for_branch_entry` (= `CHAIN_RECORD`), `effective_state_condition = NOT_REPRESENTED`, `local_representation` ∈ {`COMPLETE_LOCAL`, `PARTIAL_LOCAL`}.

| Construción | local_predicate | chain_record | local_representation |
|---|---|---|---|
| Condicionantes fixed | Fórmula (`N` por átomo) | [(fórmula, TRUE)] | COMPLETE_LOCAL |
| IF, THEN | p₀ | [(p₀, TRUE)] | COMPLETE_LOCAL |
| ELSE dun IF sen ELSEIF | — | [(p₀, FALSE)] | COMPLETE_LOCAL |
| ELSEIF k-ésimo | p_k | [(p₀, F), …, (p_{k−1}, F), (p_k, T)] | PARTIAL_LOCAL (o predicado local só non basta; o rexistro si) |
| ELSE final con n ELSEIF | — | [(p₀, F), (p₁, F), …, (p_n, F)] | PARTIAL_LOCAL (a negación de p₀ só non basta) |
| DOW/DOWxx, corpo | p | [(p, TRUE)] por iteración | COMPLETE_LOCAL |

- **Fontes:** IF/ELSEIF/ELSE CD-R 7.4/7.5 (IFxx verificado 7.3); ELSEIF = ELSE + IF CD 7.4; DOW cero ou máis veces CD 7.4; páxina DOW CD-R 7.4/7.5.
- **Non se afirma:** que a instrución suxeito se execute (LEAVE, ITER, GOTO, RETURN, LEAVESR e excepcións poden saltala); nada sobre as condicións exteriores; a fórmula de estado (d).
- **Primarios:** D = orixe; R = papel e índice na cadea (THEN, ELSEIF_k, ELSE, DOW_BODY). `local_predicate` e `chain_record` son atributos (avaliación 4.4).

### 13.4 OccurrenceSet (CALL_SITE en expresión)

| Aspecto | Contrato |
|---|---|
| FOI | Chamadas co mesmo destino e argumentos canónicos na mesma instrución comparten D e, por tanto, FOI |
| Identidade de cada aparición | InstancePos canónica do intervalo da chamada (desde o destino ata o peche dos argumentos) |
| Procedencia | Por entrada: (FactProduction, vista, intervalo na vista, cadea de mapas) |
| Multiplicidade | Número de entradas con identidade distinta |
| Cobertura | Estados de 4.4 (`COMPLETE`, `PARTIAL`…) referidos á instrución suxeito |
| Agregación | Unión por identidade. A mesma InstancePos de varias producións → unha entrada con varias procedencias |
| Duplicación artificial | A mesma InstancePos informada dúas veces por unha produción → unha entrada; diagnóstico `DUPLICATE_OBSERVATION`. Non aumenta a multiplicidade |
| Chamadas repetidas reais | InstancePos distintas → entradas distintas |
| Produtor sen posicións | Entrada `ANONYMOUS(n)`. A multiplicidade compárase como cantidade (`COUNT_EXACT` / `COUNT_WRONG`); as entradas individuais son `NOT_EVALUABLE_ENTRY` (aliñamento imposible) |
| Imprecisión | Se dúas aparicións non se poden separar → `ALIGNMENT_AMBIGUOUS`; multiplicidade cota inferior (`COUNT_AT_LEAST(n)`) |
| Avaliación | MISSING_ENTRY / EXTRA_ENTRY segundo 4.4 |

**Multiplicidade localizada e anónima (v0.1.2).** Cada produción p achega dúas cousas separadas:

| Compoñente | Definición |
|---|---|
| L_p | Entradas localizadas (con InstancePos) |
| T_p | Afirmación de cantidade total, se existe: explícita (`ANONYMOUS_TOTAL(n)`), ou implícita = \|L_p\| cando a cobertura do atributo é `COMPLETE`. Con cobertura `PARTIAL` e sen afirmación explícita, T_p non existe |
| Resto anónimo de p | T_p − \|L_p\|. Se T_p < \|L_p\| → diagnóstico interno `COUNT_BELOW_LOCATED` e T_p descártase |

**Agregación por FOI:**
- L = unión de L_p por identidade (InstancePos). As entradas localizadas consérvanse coa súa procedencia.
- **As cantidades non se suman.** As T_p son afirmacións sobre a **mesma** magnitude (a multiplicidade total), non achegas parciais.
- Consenso de cantidade: se todas as T_p existentes son iguais e ≥ \|L\| → T. Se difiren → `COUNT_CONFLICT`. Se algunha é < \|L\| → `COUNT_CONFLICT` (afirmación incompatible coas localizacións).
- **Non se fusiona** unha cantidade anónima con entradas localizadas doutra produción. Que dúas producións coincidan na cantidade non demostra que se refiran ás mesmas aparicións. A produción anónima nunca se engade como procedencia dunha entrada localizada.

**Que se pode afirmar:**
- cada entrada de L como aparición localizada;
- multiplicidade ≥ \|L\|, se a identidade das entradas é fiable;
- a cantidade T só se existe consenso;
- o resto sen aliñar (T − \|L\|) como cantidade, sen identidade.

**Avaliación de atributos:**

| Situación | Resultado |
|---|---|
| Entrada localizada que coincide co golden | `EXACT` |
| Entrada golden sen localizar, con resto anónimo > 0 nalgunha produción | `NOT_EVALUABLE_ENTRY`: o resto podería corresponderlle. Non se sabe cal, así que son todas as entradas golden sen localizar |
| Entrada golden sen localizar, sen resto e con cobertura `COMPLETE` | `MISSING_ENTRY` |
| Entrada localizada sen golden | `EXTRA_ENTRY` / `UNREVIEWED_ENTRY` (4.4) |
| Cantidade | `COUNT_EXACT` (T = multiplicidade golden), `COUNT_WRONG`, `COUNT_CONFLICTED` (`COUNT_CONFLICT`), `COUNT_AT_LEAST(\|L\|)` (sen T) |

- `HIT_CLEAN` require resto anónimo = 0 e ausencia de `COUNT_CONFLICT`.
- Un HIT con resto > 0 ou `COUNT_CONFLICTED` é, como mínimo, `HIT_ATTR_UNRESOLVED`.

Estado: PROVISIONAL (GF-19). Non se pode pechar formalmente ata validar coa anotación piloto se os produtores reais declaran de forma fiable a cobertura e as cantidades.

### 13.5 Fóra do MVP

SQLRPGLE; RPG III; ciclo; I/O-specs como familias; DBCS; LOOP_CONTROL; STRUCTURAL_MEMBERSHIP; condición de estado efectiva; resolución N8 (salvo RECORD_LOCK_INTENT).

---

## 14. Casos de validación

Ningún caso executado. As revisións de casos existentes van marcadas con *(rev. v0.1.1)*.

### 14.1 Métricas e identidade (M)

| ID | Caso | Esperado | Valida |
|---|---|---|---|
| M-01 | 4 consistentes + 1 {E,U} (\|GP\|=5) | TP_cons=4, TP_any=5 | 3.3, 7.5 |
| M-02 | ARG nun GP | SUBSTITUTION; FP=1, FN=1 | 7.3 |
| M-03 | EXACT + ARG no mesmo GP | HIT + FP_EXCESS | 7.3 |
| M-04 | UR con POTENTIAL a un GP non detectado | P/R_min=0,75; P/R_max=1,0 | 7.6 |
| M-05 | USES EXHAUSTIVE con entidade extra | FP_UNSLOTTED | 6.5, 7.4 |
| M-06 | Exhaustivo vs non | FP vs UR | 7.6 |
| M-07 | UR con POTENTIAL múltiple | Emparellamento máximo | 7.6 |
| M-08 | Denominadores cero | Non definida | 7.5 |
| M-09 | GP e GN coa mesma clave e P | I1 | 6.6 |
| M-10 | Dous EXACT + LOC | Colapso FOI; HIT + FP_EXCESS | 4.2 |
| M-11 | Candidato con dúas arestas | Imposible (invariante) | 7.2 |
| M-12 | Dous valores E, cardinalidade 1 | Un HIT ou ningún | 7.3 |
| M-13 | UR competindo (POTENTIAL) | Emparellamento máximo | 7.6 |
| M-14 | FOI {E,R,U} | CONTRADICTORY; NOT_ADMITTED | 3.3 |
| M-15 | Slot con candidatos distintos en M_cons e M_any | Informe de diferenzas | 7.5 |
| M-16 | OPAQUE vs INDEX(1) | CONSERVATIVE | 4.4 |
| M-17 | Tres LOC | 1 HIT, 2 FP_EXCESS | 7.3 |
| M-18 | GN_VIOLATION con aresta ARG | Fóra do emparellamento | 7.4 |
| M-19 | Selectores distintos no mesmo intervalo | ATTRIBUTE_CONFLICT | 4.4 |
| M-20 | Golden OPAQUE, produción concreta | UNVERIFIABLE_MORE_SPECIFIC | 4.4 |
| M-21 | {E,R} sobre GP | NOT_ADMITTED / HIT | 3.3 |
| M-22 | Dúas cabezas | BOUNDARY_ERROR; FP; dous FN | 7.1 |
| M-23 | Comentario final | EXACT (canónico) | 2.2, 7.1 |
| M-24 | Sen última continuación | LOC | 7.1 |
| M-25 | Entrada en intervalo non analizado | NOT_EVALUABLE_ENTRY | 4.4 |
| M-26 | COMPLETE contradito | ATTRIBUTE_CONFLICT(coverage_claim) | 4.4 |
| M-27 | NOT_SUPPORTED | HIT_ATTR_UNRESOLVED | 8.2 |
| M-28 | IN-ORIG e IN-EXP | Unha entrada, dúas procedencias | 5.3 |
| M-29 | Intervalo impreciso | ALIGNMENT_AMBIGUOUS | 5.3 |
| M-30 | USES con outra entidade | Sen ARG | 7.1 |
| M-31 | SETS_INDICATOR con efecto distinto | ARG | 7.1 |
| M-32 | BOUNDARY_ERROR {E,U} | FP en ambas solucións | 7.4 |
| M-33 | Copia dúas veces, observada unha | Instancia do suxeito | 5.3 |
| M-34 | Descodificacións distintas | Aliñamento por bytes | 5.3 |
| M-35 | BOUNDARY_ERROR + GN_VIOLATION | Un FP, dous sinalizadores | 7.4 |
| M-36 | `x = f(a) + f(a)` | Un FOI; OccurrenceSet 2 | 13.4 |
| **M-37** | Dous parsers clasifican de forma distinta (EVAL implícito vs subcampo) o mesmo intervalo físico | Mesmo SubjectLocator; un FOI por FSK; `CLASS_DISAGREEMENT` como metadato | 2.2 |
| **M-38** | E = 0; só FOI {U} sobre GP | P_min e P_max non definidas; R_min = R_max = 0; slots MISSED_UNDETERMINED | 7.6 (9) |
| **M-39** | E = 5: TP_cons = 3, FP = 1, N_UR = 1 (admit_cons; POTENTIAL a un GP libre); \|GP\| = 4 | P_min = 3/5; P_max = 4/5; R_min = 3/4; R_max = 4/4 | 7.6 |
| **M-40** | Tres UR consistentes con POTENTIAL ao mesmo GP libre | M = 1; P_max = (a+1)/E | 7.6 (3) |
| **M-41** | Un UR sen POTENTIAL a GP existentes, slot novo baixo A-SLOT; a = 2, b = 4, E = 4 | R_max = (2+0+1)/(4+1) = 0,6; P_max = 3/4 | 7.6 (6) |
| **M-42** | Un UR {E,U} e un FOI {U} sobre o mesmo slot potencial | {E,U}: en E, en UR_any, non en UR_cons. {U}: fóra de E e de UR | 7.6 |
| **M-43** | FOI con dúas producións E: unha NOT_DEPENDENT e outra DEPENDENT_ASSUMED | FOI NOT_DEPENDENT (prevalece o soporte con menos supostos) | 3.3, 10.2 |
| **M-44** | Unidade ASSUMED con rexión recuperada en BEGSR | Métricas en dous estratos; cifra conxunta só como MIXED | 10.2 |
| **M-45** | Dúas chamadas idénticas en intervalos distintos | Un FOI; dúas entradas | 13.4 |
| **M-46** | Tres chamadas idénticas; o parser informa de dúas e cobertura COMPLETE | MISSING_ENTRY; HIT_ATTR_ERROR | 13.4, 4.4 |
| **M-47** | Catro chamadas; cobertura PARTIAL cun intervalo non analizado que contén unha | 3 avaliadas; 1 NOT_EVALUABLE_ENTRY; HIT_ATTR_UNRESOLVED | 13.4 |
| **M-48** | O extractor informa dúas veces a mesma InstancePos | Unha entrada; DUPLICATE_OBSERVATION | 13.4 |
| **M-49** | Parser sen posicións: "2 chamadas"; golden 2 | ANONYMOUS_TOTAL(2); COUNT_EXACT; entradas NOT_EVALUABLE_ENTRY | 13.4 |
| **M-50** | P1: ANONYMOUS_TOTAL(2). P2: dúas InstancePos, cobertura COMPLETE (T₂ = 2). Golden: 2 aparicións | L = 2 (só de P2); T = 2 por consenso; sen fusión (P1 non é procedencia das entradas); 2 EXACT; COUNT_EXACT; HIT_CLEAN | 13.4 |
| **M-51** | Como M-50, pero P2 con cobertura PARTIAL (sen T₂) | L = 2; T = 2 (só P1); resto anónimo = 0; avaliación igual; a cantidade ten un único apoio | 13.4 |
| **M-52** | P1: ANONYMOUS_TOTAL(3). P2: dúas InstancePos, COMPLETE (T₂ = 2). Golden: 3 | COUNT_CONFLICT (3 ≠ 2); L = 2 EXACT; a terceira entrada golden **NOT_EVALUABLE_ENTRY** (resto anónimo de P1 = 1); HIT_ATTR_UNRESOLVED | 13.4 |
| **M-53** | Como M-52, pero P2 PARTIAL | T = 3 (só P1); resto 1; terceira entrada golden NOT_EVALUABLE_ENTRY; COUNT_EXACT; HIT_ATTR_UNRESOLVED (resto > 0) | 13.4 |
| **M-54** | Unha produción con L_p = 2 e ANONYMOUS_TOTAL(3). Golden 3 | Resto 1; 2 EXACT; 1 NOT_EVALUABLE_ENTRY; COUNT_EXACT; HIT_ATTR_UNRESOLVED | 13.4 |
| **M-55** | Unha produción con L_p = 3 e ANONYMOUS_TOTAL(2) | `COUNT_BELOW_LOCATED`; T_p descártase; COUNT_AT_LEAST(3) | 13.4 |
| **M-56** | P1: ANONYMOUS_TOTAL(2); P2: ANONYMOUS_TOTAL(2); ningunha localización | T = 2; non se suma (non 4); todas as entradas golden NOT_EVALUABLE_ENTRY | 13.4 |

### 14.2 Golden (G)

| ID | Caso | Esperado | Valida |
|---|---|---|---|
| G-01 | GN(S, CALL_SITE, \*) + GP en S | I1 | 6.6 |
| G-02 | GP DYNAMIC + GN BOUND | I2 | 6.6 |
| G-03 | GP RECORD_LOCK_INTENT sen IO_OPERATION | CONFLICTED_SLOT (I6) | 6.6 |
| G-04 | GU dentro dun GN amplo | Válido | 6.6 |
| G-05 | GU + GN instanciado | I9 | 6.6 |
| G-06 | EXHAUSTIVE con GU | Sen GN implícito para o GU | 6.5 |
| G-07 | GN aniñados | Aviso | 6.6 |
| G-08 | Dous GP con D igual | I3 | 6.6 |
| **G-09** | EXHAUSTIVE(S, USES); un candidato con entidade non anotada | FP_UNSLOTTED (GN implícito materializado) | 6.5 |
| **G-10** | EXHAUSTIVE(S, USES); ningún produtor observa a clave X | Ningún GN implícito; ningunha métrica afectada | 6.5 |
| **G-11** | EXHAUSTIVE nun contedor que solapa NRT | Rexeitamento da marca (I10) | 6.5 |
| **G-12** | Dous parsers con claves extra distintas no mesmo contedor exhaustivo | K_obs = unión; cada parser FP só polos seus | 6.5 |
| **G-13** | IF / ELSE | THEN: [(p₀,T)]; ELSE: [(p₀,F)]; ambos COMPLETE_LOCAL | 13.3 |
| **G-14** | IF / ELSEIF / ELSE | ELSEIF: [(p₀,F),(p₁,T)] PARTIAL_LOCAL; ELSE: [(p₀,F),(p₁,F)] | 13.3 |
| **G-15** | IF / ELSEIF / ELSEIF / ELSE | ELSE: [(p₀,F),(p₁,F),(p₂,F)]; un rexistro só con p₀ → atributo WRONG/MISSING_ENTRY | 13.3 |
| **G-16** | Instrución dentro do segundo ELSEIF | chain_record con tres elementos; effective_state_condition NOT_REPRESENTED | 13.3 |
| **G-17** | Instrución dentro do ELSE final; p₁ contén unha chamada con efectos laterais | chain_record correcto; ningunha fórmula de estado | 13.3 |
| **G-18** | O mesmo membro `/COPY` incluído en MAIN e dentro dun procedemento | Dous conxuntos de slots por InstancePos; RefExpr con ámbitos distintos; `applies_to_all_instances` rexeitado para USES (I11) | 6.3 |
| **G-19** | Mesmo corpus e golden; ComparisonRun A co parser X só; ComparisonRun B con X e Y | P, R e FP de X idénticos en A e B; K_obs e GN implícitos informados distintos; os dous K_obs reproducibles desde os metadatos de 6.5 | 6.5 |
| **G-20** | Reexecución da ComparisonRun B cos mesmos metadatos | K_obs materializado co mesmo hash | 6.5 |

### 14.3 Resincronización, estrutura e resolución (RS)

| ID | Caso | Esperado | Valida |
|---|---|---|---|
| RS-01 | Literal non pechado polo pre-lexer | Ata coincidencia S4a/S5a ou fin | 13.1 |
| RS-02 | `''` como peche | `;` común | 13.1 |
| RS-03 | `/* */` SQL non pechado | Peche da instrución SQL | 13.1 |
| RS-04 | Liña `+` SQL fixed como RPG | `/END-EXEC` posicional (CD 7.2) | 13.1 |
| RS-05 | Continuación D non recoñecida | Seguinte especificación | 13.1 |
| RS-06 | Perda de `;` | `;` común | 13.1 |
| RS-07 | `END-DS` non recoñecido | Pilas iguais ou fin | 13.1 |
| RS-08 | `/DEFINE` omitido con `/IF` dependente | Fin da unidade | 13.1 |
| RS-09 | `/ENDIF` mal emparellado | Fin | 13.1 |
| RS-10 | Copia aniñada mal resolta | Retorno se S6/S8 iguais | 13.1 |
| RS-11 | Modo non restaurado | Fin da unidade incluínte | 13.1 |
| RS-12 | DBCS SO sen SI | PV | 5.1 |
| RS-13 | ENDIF como comentario | Sen recuperar ata áncora | 9, 10 |
| RS-14 | `/SET` non visto | Ningunha familia MVP | 12 |
| RS-15 | `dcl-f` en rexión de erro | RECORD_LOCK_INTENT contaminado | 12 |
| RS-16 | ELSE perdido | Ata ENDIF con pila igual | 13.1 |
| RS-17a | Inicio de `**` mal detectado | Fin | 13.1 |
| RS-17b | Bloque de datos mal asignado | L-SEM contaminado | 13.1 |
| RS-18 | ELSE fóra de IF | *(rev. v0.1.2)* TRANSITION_INVALID; STRUCTURE_CONTRADICTION_OBSERVED; SOURCE_VALIDITY sen cambio; recuperacións bloqueadas | 9.3, 10.1 |
| RS-19 | X global contaminado, X local | Locais non contaminadas | 12.3 |
| RS-20 | `**` sen nome mal asignado | L-SEM | 12 |
| RS-21 | `/SET` diverxente | Ningunha familia MVP | 12 |
| RS-22 | Corpo de DOU | Sen slot CONDITIONED_BY | 13.3 |
| RS-23 | MONITOR mal emparellado | *(rev. v0.1.3)* TRANSITION_INVALID; STRUCTURE_CONTRADICTION_OBSERVED; recuperacións bloqueadas | 9.3, 10.1 |
| RS-24 | END fixed con MONITOR na cima | UNCERTAIN | 9.3 |
| RS-25 | SELECT aniñado en IF | Pila mantida | 9.2 |
| RS-26 | `d1 LIKE(x)`, x contaminado | SHAPE en d1 | 12.2 |
| RS-27 | Opcode descoñecido en IF | S11, S6b UNCERTAIN; ENDIF non recupera | 9.4, 10.3 |
| RS-28 | IF aberto en subrutina, ENDSR sen ENDIF | *(rev. v0.1.2)* `TRANSITION_INVALID(GROUP_SPLIT_AT_ENDSR)`; INVALID; STRUCTURE_CONTRADICTION_OBSERVED | 10.3 |
| RS-29 | END fixed con FOR_EACH na cima | *(rev. v0.1.1)* UNCERTAIN; sen pop | 9.3 |
| RS-30 | `DCL-ENUM` non recoñecido | S6 UNCERTAIN | 9.4 |
| RS-31 | LIKEDS contaminado | `d.campo` RESOLUTION | 12.2 |
| RS-32 | Só INZ | VALUE | 12 |
| RS-33 | Saída a global contaminada con local homónima | Contaminada | 12.3 |
| RS-34 | Opcode descoñecido entre BEGSR e ENDSR | *(rev. v0.1.1)* S11 UNCERTAIN → recupera en ENDSR (cond.); S6b UNCERTAIN, sen recuperación | 10.3 |
| RS-35 | `DCL-XYZ` descoñecido | S6 UNCERTAIN; sombra no seguinte `DCL-PROC` | 10.3 |
| RS-36 | Nome con S6 UNCERTAIN | UNDECIDED → tres pilas | 9.4 |
| RS-37 | ENDIF tras opcode descoñecido | Non recupera | 10.3 |
| RS-38 | DS fixed + D standalone | Terminación implícita (PV) | 9.1 |
| RS-39 | ELSEIF en IF fiable | Transición; CONDITIONED_BY con chain_record | 9.3, 13.3 |
| RS-40 | Incerteza sen procedementos posteriores | UNCERTAIN ata o fin | 10.4 |
| RS-41 | `LIKE(y)` antes de y | UNKNOWN(order_rule_pending) → GU | 11.4 |
| RS-42 | Subcampo EXTNAME posterior | GU | 11.4 |
| RS-43 | DIM contaminado | SHAPE en USES/DEFINES | 12.3 |
| RS-44 | INZ diverxente | VALUE | 12 |
| RS-45 | Nome global posible desde EXTNAME | OPEN_WITH_CANDIDATES → GU | 11.3 |
| RS-46 | Opcode descoñecido en IF do principal e despois BEGSR | S11 UNCERTAIN → recupera en BEGSR (cond.); S6b non | 10.3 |
| RS-47 | ENDSR con S11 UNCERTAIN | S11 := [] (cond.); S6b sen cambio | 10.3 |
| RS-48 | `DCL-DS` sen `END-DS` + `DCL-PROC` | PROVISIONAL; sombra | 10.3 |
| RS-49 | P-spec E con S6 UNCERTAIN | S11/S6b sombra; S6 non | 10.3 |
| RS-50 | ASSUMED vs EVIDENCED | Mesmos feitos; estrato distinto | 10.1–10.2 |
| RS-51 | END fixed con MONITOR | UNCERTAIN | 9.3 |
| RS-52 | `arr(i)` con DIM posterior | Slot USES avaliable; atributo NOT_EVALUABLE_ENTRY | 11.4 |
| **RS-53** | BEGSR con S11 RELIABLE e baleira | Sen cambio en S11; S6b push(SR) | 10.3 |
| **RS-54** | BEGSR con S11 RELIABLE [IF] | *(rev. v0.1.2)* GROUP_SPLIT_AT_BEGSR; INVALID; STRUCTURE_CONTRADICTION_OBSERVED (`UNATTRIBUTED` se ASSUMED); recuperacións bloqueadas; a pila non se borra en silencio | 10.1, 10.3 |
| **RS-55** | BEGSR con S11 UNCERTAIN, sen contradición observada previa | S11 := [] condicional | 10.3 |
| **RS-56** | BEGSR con S11 INVALID | *(rev. v0.1.2)* Segue INVALID (absorbente; I-SM-1) | 9.4, 10.3 |
| **RS-57** | ENDSR con S11 RELIABLE e baleira | Sen cambio; S6b pop | 10.3 |
| **RS-58** | ENDSR con S11 RELIABLE [DO_FAMILY] | *(rev. v0.1.2)* GROUP_SPLIT_AT_ENDSR; INVALID; STRUCTURE_CONTRADICTION_OBSERVED | 10.3 |
| **RS-59** | BEGSR dentro dunha SR aberta (S6b RELIABLE [SR]) | S6b UNCERTAIN; NESTED_BEGSR_RULE_PENDING | 10.3 |
| **RS-60** | Vista EVIDENCED que produce TRANSITION_INVALID | *(rev. v0.1.2)* SOURCE_VALIDITY segue EVIDENCED; STRUCTURE_CONTRADICTION_OBSERVED con atribución `ANALYSIS_ERROR_LIKELY`; recuperacións bloqueadas no resto da vista | 10.1 |
| **RS-61** | Fonte limitado mixto: FOR-EACH free pechado por END fixed | UNCERTAIN (P-LAB-END); PV de forma fixed de FOR-EACH | 9.2–9.3 |
| **RS-62** | S11 INVALID; despois opcode descoñecido; despois BEGSR | *(rev. v0.1.2)* S11 segue **INVALID** en ambos pasos (non pasa a UNCERTAIN); UNKNOWN_ELEMENT emitido; sen recuperación; S6b pasa de RELIABLE a UNCERTAIN polo opcode descoñecido | 9.4, 10.5 |
| **RS-63** | S6b RELIABLE con contradición observada en S11 previamente; despois opcode descoñecido (S11 xa INVALID); despois BEGSR | S11 INVALID; S6b UNCERTAIN e non recuperable (bloqueo) | 10.1, 10.5 |
| **RS-64** | Contradición en S6b (ENDSR con S6b baleira); despois S11 pasa a UNCERTAIN por opcode descoñecido; despois BEGSR | S11 segue UNCERTAIN (recovery_blocked); S6b INVALID | 10.1, 10.3 |
| **RS-65** | Corpus ILL sen obxecto, transición inválida | SOURCE_VALIDITY ASSUMED (sen cambio); atribución `UNATTRIBUTED` | 10.1 |
| **RS-66** | Obxecto compilado existente, correspondencia D1–D5 non demostrada | ASSUMED; diagnóstico OBJECT_CORRESPONDENCE_UNPROVEN | 10.1 |
| **RS-67** | Correspondencia exacta; o obxecto compilouse con DEFINE(X) e a nosa vista ten X descoñecido | Vista ASSUMED; diagnóstico COMPILE_CONTEXT_NOT_REPRODUCED | 10.1 |
| **RS-68** | Unidade con contradición observada na liña 40; feitos estruturais da liña 20 recuperados antes | Os feitos da liña 20 conservan a súa condición (non hai efecto retroactivo); desde a liña 40 non hai recuperacións | 10.1, 10.2 |
| **RS-69** | END free con S11 RELIABLE [IF] | TRANSITION_INVALID(END_IN_FREE); S11 INVALID (non se fai pop); STRUCTURE_CONTRADICTION_OBSERVED; recovery_blocked | 9.3, 10.5 |
| **RS-70** | END free con S11 RELIABLE e baleira | Igual: S11 INVALID, diagnóstico e bloqueo (regra independente da pila) | 9.3, 10.5 |
| **RS-71** | END free con S6 [PROC] RELIABLE e S6b RELIABLE baleira | S6 e S6b seguen RELIABLE; S11 INVALID; recovery_blocked | 9.3, 10.1 |
| **RS-72** | Tras RS-69: BEGSR e despois ENDSR | S11 segue INVALID; S6b fai push e pop (transicións ordinarias, non recuperacións); ningunha recuperación | 10.3, 10.5 |
| **RS-73** | Tras RS-69: opcode descoñecido, BEGSR, `DCL-PROC` | S11 INVALID en todo o percorrido (I-SM-1); S6b UNCERTAIN polo opcode e sen recuperación; `DCL-PROC` sen efecto (bloqueo) | 9.4, 10.3, 10.5 |
| **RS-74** | END free con S11 UNCERTAIN | S11 pasa a INVALID; diagnóstico e bloqueo | 9.3, 10.5 |
| **RS-75** | END free con S11 xa INVALID | Segue INVALID; emítese de novo o diagnóstico; o bloqueo xa estaba activo | 9.3, 10.5 |

---

## 15. Decisións

| ID | Decisión | Orixe | Estado | Fonte IBM | Casos |
|---|---|---|---|---|---|
| GF-01 | UnitId/UnitVersionId separados; SourcePos en bytes; NodeLocator físico sen clase MSL; SubjectLocator independente do parser | 6.7.1; **v0.1.1** | ADOPT | — | M-37 |
| GF-02 | NodeCorrespondence e FactCorrespondence | 6.7.2–6.7.3 | PROVISIONAL | — | — |
| GF-03 | FSK = familia@versión + (D, R) | 6.7.2–6.7.9 | ADOPT | — | M-10, M-19 |
| GF-04 | RefExpr; resolución separada | 6.7.3 | ADOPT | — | — |
| GF-05 | Agregación de producións e condicións (3.3) | 6.7.5–6.7.7; v0.1.1 | ADOPT | — | M-01, M-14, M-21, M-43 |
| GF-06 | FactAttributes e MISSING_ENTRY | 6.7.7–6.7.8 | ADOPT | — | M-25..M-27 |
| GF-07 | Mapas funcionais condicionados e ρ 1:N | 6.7.9; v0.1.1 | ADOPT | — | M-28, M-29, M-33, M-34 |
| GF-08 | H-COORD-1 | 6.6.5 | PV | — | — |
| GF-09 | GOLD-FULL, NRT, GOLD-COND; GoldVersionId e versións semánticas fixadas por golden | 6.7.2; v0.1.1 | ADOPT | — | — |
| GF-10 | GN/GU/EXHAUSTIVE; I1–I11 | 6.7.6–6.7.7; v0.1.1 | ADOPT | — | G-01..G-12, G-18 |
| GF-11 | Arestas con cont(f) e (D, R) | 6.7.8–6.7.9 | ADOPT | — | M-22..M-24, M-30, M-31 |
| GF-12 | Bosque de estrelas | 6.7.9 | ADOPT (INF formal) | — | M-11 |
| GF-13 | Emparellamento A | 6.7.9 | ADOPT | — | M-02, M-03 |
| GF-14 | Sinalizadores ortogonais | v0.1 | ADOPT (revisar con M-35) | — | M-18, M-35 |
| GF-15 | Métricas; E sen FOI {U}; N_UR | 6.7.6–6.7.9; v0.1.1 | ADOPT | — | M-01, M-15, M-32, M-38 |
| GF-16 | Cotas (7.6) | 6.7.4–6.7.5; v0.1.1 | Método e razoamento ADOPT; A-SLOT/C-POT PROVISIONAL | — | M-04, M-07, M-13, M-38..M-42 |
| GF-17 | Clasificación HIT | 6.7.8–6.7.9 | ADOPT | — | M-27 |
| GF-18 | Fichas (13.3) | 6.7.4–6.7.6 | PROVISIONAL | — | — |
| GF-19 | OccurrenceSet (13.4), con multiplicidade localizada/anónima sen suma nin fusión | v0.1; v0.1.1; **v0.1.2** | PROVISIONAL | — | M-36, M-45..M-56 |
| GF-20 | Bloqueo en tres familias | 6.7.5 | ADOPT | CHAIN CD 7.2 (vixencia INF) | RS-15 |
| GF-21 | CONDITIONED_BY con catro niveis; chain_record no MVP; fórmula de estado fóra | 6.7.6–6.7.7; **v0.1.1** | ADOPT (estrutura); fontes CD-R | 7.4 CD (ELSEIF = ELSE+IF; DOW) | G-13..G-17, RS-22, RS-39 |
| GF-22 | Pilas S6, S6b, S11 | 6.7.7–6.7.8 | ADOPT | 7.4 CD | RS-27..RS-37 |
| GF-23 | Incerteza por espazo sintáctico | 6.7.8 | ADOPT | — | RS-34..RS-36 |
| GF-24 | Opcode descoñecido nunca non estrutural | 6.7.7 | ADOPT | — | RS-27 |
| GF-25 | SOURCE_VALIDITY ∈ {EVIDENCED, ASSUMED} por produción, sustentada só por evidencia independente (inclúe o contexto de compilación da vista); estratificación | 6.7.9; v0.1.1; **v0.1.2** | ADOPT (deseño); a recuperación do contexto de compilación é PV (PV-19) | — | M-43, M-44, RS-50, RS-65..RS-67 |
| GF-26 | BEGSR/ENDSR recuperan S11 **só desde UNCERTAIN**; RELIABLE non baleira → GROUP_SPLIT | 6.7.9; **v0.1.1** | ADOPT (condicional) | 7.4 CD | RS-46, RS-47, RS-53..RS-58 |
| GF-27 | BEGSR non recupera S6b | 6.7.9 | PROVISIONAL (non recupera) | — | RS-34, RS-59 |
| GF-28 | Áncoras de procedemento | 6.7.9 | PROVISIONAL (sombra) | 7.1 CD (vixencia INF) | RS-48, RS-49 |
| GF-29 | Terminadores como áncoras da súa pila | 6.7.8–6.7.9 | REJECT | — | RS-37 |
| GF-30 | END fixed con MONITOR **ou FOR_EACH** → UNCERTAIN; END free → `TRANSITION_INVALID(END_IN_FREE)` | 6.7.9; v0.1.1; **v0.1.3** | ADOPT (modelo); regras PV (END fixed) / CD-R 7.5 (END free) | Contradición 7.4 vs RDi 9.6 | RS-24, RS-29, RS-51, RS-61, RS-69..RS-75 |
| GF-31 | Ámbito local/global | 6.7.7 | ADOPT | CD-R 7.4/7.5; verificado 7.1/7.2 | RS-19, RS-33 |
| GF-32 | Orde: só metadato; order_rule_pending → GU | 6.7.9 | ADOPT | — | RS-41, RS-42, RS-52 |
| GF-33 | Contaminación con consumes | 6.7.7–6.7.8 | Definición ADOPT; validación PROVISIONAL | — | RS-31..RS-33, RS-43, RS-44 |
| GF-34 | AMBIGUOUS con motivo e forma | 6.7.8 | ADOPT | — | RS-45 |
| GF-35 | Resincronización en catro niveis | 6.7.3–6.7.5 | Estrutura ADOPT; suficiencia PROVISIONAL | — | RS-01..RS-23 |
| GF-36 | Contrato IN-EXP | 6.7.3; v0.1.1 | ADOPT; H1–H3 PV | Apéndice E CD 7.2 | M-28 |
| GF-37 | FOR-EACH: recoñecemento incondicional; dispoñibilidade condicional | 6.7.7 | ADOPT | What's New in 7.5 (CD); PTF PV | RS-29, RS-61 |
| **GF-38** | Slots por InstancePos; `applies_to_all_instances` con condicións | **v0.1.1** | ADOPT | — | G-18 |
| **GF-39** | Universo de EXHAUSTIVE = K_ann ∪ K_obs; GN implícito só materializado; rexeitamento de GN só sobre explícitos | **v0.1.1** | ADOPT | — | G-09..G-12 |
| GF-40 | INVALID absorbente por pila; elemento descoñecido non o rebaixa a UNCERTAIN; inclúe INVALID por END_IN_FREE | v0.1.1; v0.1.2; **v0.1.3** | ADOPT (deseño) | — | RS-56, RS-62, RS-63, RS-73, RS-75 |
| GF-41 | `STRUCTURE_CONTRADICTION_OBSERVED` como diagnóstico separado de SOURCE_VALIDITY; atribución separada; bloqueo conservador de recuperacións no resto da vista; aplicable a **todo** `TRANSITION_INVALID`, incluído END_IN_FREE (opción A; I-SM-4) | v0.1.2; **v0.1.3** | ADOPT (separación e bloqueo); PROVISIONAL (vocabulario de atribución) | — | RS-18, RS-23, RS-54, RS-60, RS-64, RS-65, RS-68..RS-71, RS-74 |
| **GF-42** | K_obs pertencente a unha ComparisonRun con metadatos reproducibles; invariancia das métricas dun produtor respecto do resto | **v0.1.2** | ADOPT (metadatos); invariancia INF formal | — | G-19, G-20 |

**Rexeitadas (histórico):**
- atributos secundarios na FSK;
- suxeito na FSK;
- clase MSL no NodeLocator (v0.1);
- LOC por solapamento;
- emparellamento único con pesos;
- suma de HIT de dúas solucións;
- alternativa B;
- `M_XV⁻¹`;
- `INDEPENDENT_ASSUMED`;
- exclusión da pila de control;
- recuperación por terminador plausible;
- borrar S11 non baleira en BEGSR (v0.1);
- `SOURCE_VALIDITY = CONTRADICTED` (v0.1.1): mesturaba un erro posible do analizador cunha afirmación sobre o fonte;
- suma de cantidades anónimas e localizadas no OccurrenceSet;
- `INVALID_SYNTAX_FREE` como diagnóstico distinto con efecto implícito só en S11 (opción B, v0.1.3).

---

## 16. Anexo A: fontes IBM por release

Só fontes consultadas. **CD-R** = referencia achegada sen cotexo propio; os seus URL non se recolleron (PV-10).

| Regra | Release | Fonte | Estado |
|---|---|---|---|
| Grupos estruturados: aniñamento completo, sen partir entre detalle/total/subrutina, profundidade 100; DOW cero ou máis; DOU un ou máis; ELSEIF = ELSE + IF; FOR-EACH con ENDFOR | 7.4 | https://www.ibm.com/docs/sk/ssw_ibm_i_74/rzasd/strupro.htm | CD |
| END = calquera operación estruturada | 7.3 | https://www.ibm.com/support/knowledgecenter/en/ssw_ibm_i_73/rzasd/strupro.htm | CD 7.3; 7.4/7.5 CD-R |
| Lista de END (sen MONITOR nin FOR-EACH) | RDi 9.6 | https://www.ibm.com/support/knowledgecenter/SSAE4W_9.6.0/com.ibm.etools.iseries.ilerpg.ref.doc/topics/zzendyy.htm | CD sen release IBM i |
| ENDyy cun grupo distinto → erro | 7.1 | https://www.ibm.com/support/knowledgecenter/en/ssw_ibm_i_71/rzasd/sc092508939.htm | CD 7.1; vixencia INF |
| DOW mentres a expresión é certa | 7.3 | https://www.ibm.com/support/knowledgecenter/en/ssw_ibm_i_73/rzasd/zzdow.htm | CD 7.3; 7.4/7.5 CD-R |
| DOWxx, DOUxx | 7.3 | https://www.ibm.com/support/knowledgecenter/en/ssw_ibm_i_73/rzasd/zzdowxx.htm ; https://www.ibm.com/support/knowledgecenter/en/ssw_ibm_i_73/rzasd/zzdouxx.htm | CD 7.3 |
| IFxx e ELSE | 7.1, 7.3 | https://www.ibm.com/support/knowledgecenter/en/ssw_ibm_i_73/rzasd/zzifxx.htm ; https://www.ibm.com/support/knowledgecenter/en/ssw_ibm_i_71/rzasd/sc092508954.htm | CD; IF/ELSEIF/ELSE 7.4/7.5 CD-R |
| CASxx sen free | 7.1 | https://www.ibm.com/support/knowledgecenter/en/ssw_ibm_i_71/rzasd/sc092508912.htm | CD 7.1; vixencia INF |
| MONITOR, ON-ERROR | 7.1, 7.3 | https://www.ibm.com/support/knowledgecenter/en/ssw_ibm_i_71/rzasd/sc092508966.htm ; https://www.ibm.com/support/knowledgecenter/en/ssw_ibm_i_73/rzasd/yyerror.htm | CD |
| Program Exception/Errors (ON-ERROR) | 7.4 | https://www.ibm.com/docs/en/ssw_ibm_i_74/rzasd/progxpe.htm | CD |
| FOR-EACH base 7.5; 7.3/7.4 con PTF (2.ª metade 2020) | 7.5 | https://www.ibm.com/docs/en/ssw_ibm_i_75/rzasd/rpgrelv7r5.htm | CD; número de PTF PV |
| WHEN-IN/WHEN-IS; ENUM | Posterior a 7.5 | https://ibm.com/docs/en/ssw_ibm_i_75/rzasl/rpgrelv7r5post.htm | CD; 7.4 PV |
| Directivas | 7.4 | https://www.ibm.com/docs/ssw_ibm_i_74/rzasd/compdir.htm | CD |
| Fully free-form; modo das copias | 7.4 | https://www.ibm.com/support/knowledgecenter/ssw_ibm_i_74/rzasd/ssfree.htm | CD |
| Common Entries | 7.3 | https://www.ibm.com/support/knowledgecenter/en/ssw_ibm_i_73/rzasd/coment.htm | CD 7.3; 7.4 CD-R |
| `**FREE`/`**END-FREE` para preprocesadores | 7.2 | https://www.ibm.com/support/knowledgecenter/ssw_ibm_i_72/rzasc/preproc.htm | CD 7.2; vixencia INF |
| Cycle vs Linear | 7.4 | https://ibm.com/support/knowledgecenter/ssw_ibm_i_74/rzasd/cycvslinear.htm | CD |
| Ciclo detallado | 7.4 | https://www.ibm.com/support/knowledgecenter/ssw_ibm_i_74/rzasd/pgmcycobj.htm | CD |
| Ámbito local/global | 7.2 | https://www.ibm.com/support/knowledgecenter/ssw_ibm_i_72/rzasd/hsbscp.htm | CD 7.2; 7.4/7.5 CD-R |
| KLIST/PLIST | 7.1 | https://www.ibm.com/support/knowledgecenter/en/ssw_ibm_i_71/rzasd/sc09250870.htm | CD 7.1; 7.4/7.5 CD-R |
| Orde do subprocedemento | 7.1 | https://www.ibm.com/support/knowledgecenter/en/ssw_ibm_i_71/rzasd/sc09250867.htm | CD 7.1; vixencia INF |
| Almacenamento estático e LR | 7.1 | https://www.ibm.com/support/knowledgecenter/en/ssw_ibm_i_71/rzasd/sc092508174.htm | CD 7.1 |
| CHAIN | 7.2 | https://www.ibm.com/support/knowledgecenter/ssw_ibm_i_72/rzasd/zzchain.htm | CD 7.2; vixencia INF |
| SQL embebido en RPG | 7.2 | ssw_ibm_i_72/rzajp: rzajpembedirpg, rzajpcontinuationirpg, rzajpcommentsirpg, rzajpincludecodeirpg | CD 7.2; fóra do MVP |
| Embedded SQL programming | 7.4 | https://www.ibm.com/docs/ssw_ibm_i_74/rzajp/rzajppdf.pdf?lang=en | Existencia CD; contido CD-R |

---

## 17. Anexo B: limitacións e traballo pendente

### 17.1 PV

| ID | Descrición | Tipo | Impacto | Condición de peche | Bloquea |
|---|---|---|---|---|---|
| PV-01 P-LAB-ORDER | Orde das declaracións por clase (LIKE, LIKEDS, LIKEREC, EXTNAME, referencias simples, DIM/LEN con constante; cualificadas ou non; QUALIFIED ou non; fixed/free) | Laboratorio 7.4 e 7.5 por separado | GU por orde | Compilar a matriz; RNF, listing, obxecto | Validación |
| PV-02 P-LAB-END | END con MONITOR e con FOR-EACH; forma fixed de FOR-EACH | Laboratorio / documentación por release | S11 fixed | Erros e listing en 7.4 e 7.5 | Validación |
| PV-03 P-LAB-NEST | Subrutinas aniñadas | Documentación / laboratorio | S6b | Regra explícita ou erro | Validación |
| PV-04 | Bloques free sen pechar antes de `DCL-PROC` | Documentación / laboratorio | Áncora S6 free | Ídem | Validación |
| PV-05 | Orde do subprocedemento en 7.4/7.5 | Documental | Áncoras P B/E | Páxina 7.4/7.5 | Validación |
| PV-06 | Terminación implícita de DS en fixed | Documental | S6, G-BOUND fixed | Regra 7.4/7.5 | Implementación de G-BOUND fixed |
| PV-07 | Táboa de opcodes | Documental | SETS_INDICATOR, IO_OPERATION, LOCK_RULE | Táboa 7.4/7.5 | Implementación desas familias |
| PV-08 | PTF de FOR-EACH en 7.4 | Documental | Perfil de capacidades | Número de PTF | Non |
| PV-09 | WHEN-IN/WHEN-IS e ENUM en 7.4 | Documental | S11, S6 | What's New since 7.4 | Non |
| PV-10 | Cotexo e URL das referencias CD-R | Documental | Trazabilidade | Rexistrar URL e texto | Non |
| PV-11 | H-COORD-1; B↔K en DBCS | Laboratorio | Coordenadas | Listing | Validación |
| PV-12 | IN-EXP H1–H3; `**FREE` de copia na saída IBM | Laboratorio / arnés | IN-EXP | *SHOWCPY; probas por candidato | Validación |
| PV-13 | Comportamentos do compilador (directivas descoñecidas, na sección de datos, `/FREE` en fully free) | Laboratorio | Diagnósticos | Listing | Non |
| PV-14 | Anotación piloto e acordo | Empírico | Fichas, OccurrenceSet, chain_record | 5–8 unidades, dúas anotadoras | Estabilidade |
| PV-15 | A-SLOT e C-POT | Empírico | Só cotas | Adxudicacións reais | Non |
| PV-16 | Suficiencia do vector de estado e da máquina de estados | Arnés | Resincronización e recuperación | RS-01..RS-75 sen diverxencias non detectadas | Validación |
| PV-17 | Atribuír unha `STRUCTURE_CONTRADICTION_OBSERVED` (ferramenta, vista ou fonte) | Laboratorio / adxudicación | Diagnóstico de atribución | Compilar a versión exacta no mesmo contexto; adxudicación humana | Non |
| **PV-18** | Representación dunha evidencia independente de **invalidez** do fonte (compilación fallida) | Deseño + laboratorio | Fóra do MVP | Definir a observación e as súas condicións (mesma versión e contexto) | Non |
| PV-19 | Que elementos do contexto de compilación (inventario de 10.1, non exhaustivo) inflúen na vista e cales se poden recuperar do obxecto, do listing ou doutra fonte, para declarar unha vista EVIDENCED | Documentación por release + laboratorio | Sen iso, todas as vistas son ASSUMED | Revisar en 7.4 e 7.5, elemento a elemento, influencia e recuperabilidade | Non (só limita EVIDENCED) |
| **PV-20** | Se os produtores reais declaran cobertura e cantidades fiables para OccurrenceSet | Empírico (PoC) | GF-19 | Probar con candidatos e anotación piloto | Non |

### 17.2 Cuestións non resoltas nesta revisión

| Cuestión | Motivo |
|---|---|
| Se END pecha MONITOR ou FOR-EACH en 7.4/7.5 | Contradición documental; require laboratorio ou páxina por release (PV-02) |
| Se FOR-EACH ten forma fixed | Non verificado (PV-02) |
| Se BEGSR pode recuperar S6b | Sen regra sobre aniñamento de subrutinas (PV-03) |
| Atribución dunha contradición estrutural observada | Non é posible estaticamente sen evidencia de compilación ou adxudicación (PV-17) |
| Que metadatos permiten reproducir o contexto de compilación dunha vista | Sen documentación por release revisada (PV-19) |
| Validez de A-SLOT e C-POT | Require adxudicacións reais (PV-15) |
| Comportamento de `applies_to_all_instances` en familias novas | Depende das fichas futuras; regra I11 xenérica |

### 17.3 Control de calidade

| Comprobación | Resultado v0.1.3 (inclúe as revisións de v0.1.2) |
|---|---|
| Contradicións entre seccións | Revisadas: NodeLocator, cotas, EXHAUSTIVE, BEGSR/ENDSR, END/FOR-EACH, CONDITIONED_BY, slots e instancias (Anexo C); contradición observada vs SOURCE_VALIDITY, INVALID absorbente, K_obs, OccurrenceSet (Anexo D); END en free coherente en 9.3, 10.1 e 10.5 (Anexo E) |
| Termos definidos | R1/R2 (2.1); E e N_UR (7.5); UR (7.6); GoldVersionId (6.1); STRUCTURE_CONTRADICTION_OBSERVED, recovery_blocked e atribución (10.1); ComparisonRun (6.5); T_p e resto anónimo (13.4) |
| PV/PROVISIONAL como ADOPT | Non: GF-27, GF-28 e GF-30 non producen afirmacións incondicionais; o inventario de PV-19 non se presenta como obrigatorio nin recuperable |
| Denominadores | E inclúe todos os candidatos; os FOI {U} quedan fóra por definición, sen ocultar erros |
| Ausencia vs negación | 3.4, 4.4, 6.5 (unha clave non observada non é negación) |
| Versión, PTF, CCSID, contexto | 2.2, 5, 9.2, 10.1 (inventario do contexto de compilación), 16 |
| Referencias cruzadas | Comprobadas: PV-16 cobre RS-01..RS-75; GF-30, GF-40 e GF-41 citan os casos de END en free; non quedan referencias a `INVALID_SYNTAX_FREE` como diagnóstico independente |

### 17.4 Revisións necesarias antes dunha especificación estable

GF-14, GF-18, GF-19, GF-21 (fontes CD-R), GF-25 (estratificación na práctica e PV-19), GF-27, GF-28, GF-30, GF-32/33, GF-35, GF-39, GF-41 (vocabulario de atribución) e o cotexo PV-10.

---

## Anexo C: cambios v0.1 → v0.1.1

| # | Sección | Problema | Corrección | Impacto |
|---|---|---|---|---|
| 1 | 2.2 | NodeLocator incluía a clase MSL, polo que a identidade dependía do parser | UnitId e UnitVersionId separados; SourcePos en bytes; NodeLocator só físico; clase MSL e áncora como metadatos; `CLASS_DISAGREEMENT` | FOI independente da clasificación; M-37 |
| 2 | 2.1, 5.1 | R1/R2 sen definir | Definidos | Editorial |
| 3 | 7.5 | Non quedaba claro se E incluía FOI {U}; o símbolo U chocaba coa valoración U | E sen FOI {U}/{R}/{R,U}; N_UR para os UNREVIEWED | Claridade |
| 4 | 7.6 | Universo de M_U sen definir; sen demostración | UR, UR_cons, UR_any; razoamento formal de cotas e de ≤ 1; E = 0 | M-38..M-42 |
| 5 | 6.5 | claves(c,fam) non definido (universo potencialmente infinito) | K_ann ∪ K_obs; GN implícito só materializado; rexeitamento de GN só explícito; I10 | G-09..G-12 |
| 6 | 10.1–10.2, 7.5 | SOURCE_VALIDITY sen efecto nas métricas; agregación non definida | Condición por produción; agregación por menor suposto; estratos; CONTRADICTED (substituído na v0.1.2, Anexo D) | M-43, M-44, RS-60, RS-62 |
| 7 | 10.3 | BEGSR borraba S11 sen distinguir estados | Táboa por estado; GROUP_SPLIT; INVALID non recuperable (GF-40); simetría con ENDSR; S6b sen recuperación | RS-53..RS-59 |
| 8 | 9.2–9.3 | END con FOR-EACH PV pero non propagado | Marco FOR_EACH separado; transición UNCERTAIN; GF-30 ampliada | RS-29 (rev.), RS-61 |
| 9 | 13.3 | ELSE/ELSEIF perdían as condicións anteriores | Catro niveis; chain_record; PARTIAL_LOCAL; fórmula de estado NOT_REPRESENTED | G-13..G-17 |
| 10 | 13.4 | OccurrenceSet sen contrato | Identidade por InstancePos, duplicados, ANONYMOUS, COUNT_* | M-45..M-49 |
| 11 | 6.2–6.3 | Slots sen precisar SourcePos/InstancePos | InstancePos obrigatoria con inclusións repetidas; `applies_to_all_instances`; I11 | G-18 |
| 12 | 5.4 | Contrato IN-EXP incompleto | Instancias, orixe, metadatos, modos, sintéticos e mapas explícitos | Trazabilidade |
| 13 | 6.1–6.2 | Relación entre versión semántica e golden | GoldVersionId; versións fixadas por golden; VERSION_MISMATCH | Identidade do slot |

---

## Anexo D: cambios v0.1.1 → v0.1.2

| # | Sección | Problema | Corrección | Impacto |
|---|---|---|---|---|
| 1 | 10.1, 10.3, 10.5 | `SOURCE_VALIDITY = CONTRADICTED` convertía un posible erro do analizador nun feito sobre o fonte | `STRUCTURE_CONTRADICTION_OBSERVED` (diagnóstico TOOL), SOURCE_VALIDITY só con evidencia independente, atribución separada, `recovery_blocked` | GF-25, GF-41; RS-18, RS-28, RS-54, RS-58, RS-60 revisados; RS-64..RS-68 |
| 2 | 10.1 | EVIDENCED non tiña en conta o contexto de compilación da vista | EVIDENCED require reproducir ese contexto; se non → ASSUMED con `COMPILE_CONTEXT_NOT_REPRODUCED` | RS-67; PV-19 |
| 3 | 9.4, 10.5 | Non se definía se un elemento descoñecido convertía INVALID en UNCERTAIN | Táboa de transición inequívoca; INVALID absorbente por pila; invariantes I-SM-1..3 | GF-40; RS-56, RS-62 revisados; RS-63 |
| 4 | 6.5 | K_obs non era reproducible | ComparisonRun con metadatos; contido exacto de K_obs; invariancia das métricas dun produtor | GF-42; G-19, G-20 |
| 5 | 13.4 | Multiplicidade anónima e localizada sen regras de combinación | L_p, T_p e resto anónimo; sen suma nin fusión; `COUNT_CONFLICT`; regra de NOT_EVALUABLE_ENTRY con resto > 0 | GF-19 (PROVISIONAL); M-50..M-56; PV-20 |
| 6 | 7.4 | O sinalizador `CONTRADICTION` podía confundirse co diagnóstico estrutural | Renomeado `CONTRADICTORY` | Editorial |
| 7 | 3.2, 10.2 | A contradición observada non tiña lugar no modelo de condicións nin nos estratos | Non é condición; contador por estrato | Claridade |

---

## Anexo E: cambios v0.1.2 → v0.1.3

| # | Sección | Problema | Corrección | Impacto |
|---|---|---|---|---|
| 1 | 9.3, 10.1, 10.5 | `INVALID_SYNTAX_FREE` invalidaba S11, pero non estaba claro se emitía o diagnóstico nin se bloqueaba recuperacións; o efecto dependía do nome | Opción A: `TRANSITION_INVALID(END_IN_FREE)`, independente do estado da pila; diagnóstico e bloqueo como calquera transición inválida; invariante I-SM-4 | GF-30, GF-40, GF-41; RS-69..RS-75; RS-23 revisado |
| 2 | 10.1 | Os elementos do contexto de compilación podían lerse como lista pechada | Marcados como exemplos; inventario pendente por release, sen afirmar obrigatoriedade nin recuperabilidade | PV-19 reformulado |
| 3 | 17.1 | PV-16 só chegaba a RS-62 | RS-01..RS-75 | Trazabilidade |
| 4 | 17.3 | O control de calidade referíase á v0.1.1 | Actualizado a v0.1.3 e engadida a comprobación de referencias cruzadas | Trazabilidade |

**Estado:** este documento segue sendo **WORKING DOCUMENT — NOT VALIDATED**.
