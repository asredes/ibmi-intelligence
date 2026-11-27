# GOLD-FULL v0.1

| Campo | Valor |
|---|---|
| Proxecto | IBM i Application Intelligence |
| Documento | GOLD-FULL — modelo de golden, identidade de feitos, métricas e estado estrutural para a PoC de parsers RPG IV |
| Versión | 0.1 |
| Data | 2026-11-20 |
| Estado | **WORKING DOCUMENT — NOT VALIDATED** |
| Investigacións de orixe | 6.6.1–6.6.5 (contrato IR), 6.7, 6.7.1–6.7.9 |
| Validación experimental | **Ningunha.** Non se executou ningún caso deste documento |

## 0. Advertencias de lectura

1. Ningunha afirmación deste documento está confirmada experimentalmente (CE). Non existe aínda laboratorio IBM i nin corpus compilado.
2. As decisións **ADOPT** son decisións de deseño do modelo. Non implican que un compilador IBM se comporte dese xeito, salvo que a regra cite unha fonte CD.
3. As regras **PROVISIONAL** e **PV** non poden producir afirmacións incondicionais. Os feitos que dependen delas producen `UNDETERMINED`, slots GU ou feitos sombra (secc. 10.4).
4. Etiquetas epistémicas:
   - **CD**: documentado por IBM. Indícanse release e fonte.
   - **CD-R**: documentado por IBM segundo unha referencia achegada pola usuaria; aínda sen cotexo propio.
   - **CD-F**: afirmación dun fabricante.
   - **CE**: confirmado experimentalmente. Non se usa neste documento.
   - **INF**: inferencia técnica.
   - **PV**: pendente de verificar.
   - **Proposta**: decisión de deseño.
5. A documentación de 7.1, 7.2 ou 7.3 **non** se usa para afirmar unha regra en 7.4/7.5. Cando só existe unha fonte doutro release, a vixencia en 7.4/7.5 indícase como INF ou PV.

---

## 1. Obxectivo e alcance

### 1.1 Obxectivo

GOLD-FULL define:

- o modelo de identidade dos feitos que produce a ferramenta;
- o modelo de verdade de referencia (golden) para avaliar parsers e extractores;
- as regras de emparellamento entre feitos producidos e golden;
- as métricas e a súa interpretación;
- o estado estrutural RPG que condiciona a produción de feitos;
- a resolución e a contaminación semántica que limitan a avaliación.

Serve de base para a PoC de comparación de parsers (6.7) e para a guía de anotación.

### 1.2 Alcance (MVP)

| Dentro | Fóra |
|---|---|
| RPG IV fixed, free limitado por columnas e `**FREE`, ILE, IBM i 7.4 e 7.5 | RPG III / RPG/400 |
| Especificacións H, F, D, C, P; declaracións free equivalentes | Especificacións I e O como familias de feitos |
| `/COPY`, `/INCLUDE` e directivas condicionais | SQLRPGLE (vista V-SQL), `INCLUDE` de SQL |
| Subconxunto de opcodes da secc. 13.2 | Ciclo RPG e niveis de control como familias de feitos |
| Familias de feitos da secc. 13.3 | SELECT/WHEN, MONITOR/ON-ERROR e CASxx como familias de feitos (si se seguen estruturalmente) |
| Coordenadas SBCS | DBCS (só se representa a imprecisión) |

---

## 2. Terminoloxía e modelo de identidade

### 2.1 Termos

| Termo | Definición | Orixe |
|---|---|---|
| Unidade fonte | Membro ou ficheiro fonte nunha versión concreta (H-SOURCE-BYTES) | 6.3.1 |
| Instancia de inclusión | Aparición dunha unidade incluída nunha expansión concreta; id = (instancia pai, localizador da directiva, ordinal) | 6.7.3 |
| UnitInstancePath | Cadea de instancias desde a unidade raíz | 6.7.1 |
| Vista | Secuencia de texto entregada a un proceso (IN-ORIG, IN-EXP, vista do parser) | 6.7.1, 6.7.3 |
| NodeId | Identificador opaco local a unha AnalysisRun. Sen garantía fóra dela | 6.7.1 |
| NodeLocator | Unidade-versión, UnitInstancePath, intervalo físico, clase MSL e áncora informativa | 6.7.1 |
| SubjectLocator | NodeLocator do nodo suxeito dun feito | 6.7.1 |
| G-BOUND | Golden das fronteiras de instrución e especificación | 6.7.1 |
| Token cabeza α | Opcode, palabra clave inicial ou primeiro token dunha instrución golden, definido na guía de G-BOUND | 6.7.8 |
| Contedor dun candidato, cont(f) | Instrución golden cuxo token cabeza está **e só ela** dentro de ℓ(f); se non hai ningún, a única instrución golden que contén ℓ(f); noutro caso, **indefinido** | 6.7.8 |
| RefExpr | Referencia tal como está escrita: nome normalizado, cualificación escrita, clase esperada pola sintaxe e ámbito léxico | 6.7.3 |
| Entidade base | Entidade declarada que nomea unha referencia (`ds.a` → subcampo `ds.a`; `arr(i)` → `arr`) | 6.7.5 |

### 2.2 Normalización de nomes

- RPG IV non distingue maiúsculas en nomes de variables (CD, IBM; 6.6). Os nomes normalízanse en maiúsculas no perfil de normalización.
- RPG III queda fóra do alcance.

### 2.3 Correspondencias

| Relación | Base | Demostra | Non demostra | Estado |
|---|---|---|---|---|
| `CONTENT_IDENTICAL` | Hash de bytes igual | Igualdade de contido | Mesma unidade lóxica | ADOPT |
| `SAME_LOGICAL_UNIT` | Enderezo e liñaxe de 6.2 | Mesma unidade en dous snapshots | Igualdade de contido | ADOPT |
| `RENAMED_OR_MOVED_CANDIDATE` | Enderezo distinto + contido igual ou similar | Nada definitivo | Identidade | ADOPT |
| NodeCorrespondence | `IDENTICAL_UNIT`, `UNIQUE_CONTENT_MATCH` (só dentro dunha `SAME_LOGICAL_UNIT`), `MOVED`, `AMBIGUOUS`, `NONE` | — | — | PROVISIONAL |

---

## 3. Modelo de evidencias e FactProduction

### 3.1 Canles

Os feitos de canle `SOURCE` (N6/N7) e os de canle `COMPILED_OBJECT` ou `CATALOG` pertencen a **familias distintas**. Unha canle só pode establecer as afirmacións para as que é admisible (6.5.1, D-UNC-18).

### 3.2 FactProduction

Unha produción é unha ocorrencia concreta dun feito nunha análise:

| Campo | Contido |
|---|---|
| FOI | Aparición á que pertence (secc. 4) |
| Proceso e versión | Extractor ou normalizador; versión da regra; adaptador; parser; táboas de linguaxe |
| Valoración | `E` (ESTABLISHED), `R` (REFUTED), `U` (UNDETERMINED), `C` (CONFLICTING) — modelo 6.5 |
| Cualificadores | Condicións (p. ex. `SOURCE_VALIDITY`, rama de compilación condicional) |
| Observacións de atributos | Entradas con procedencia (secc. 4.4) |
| Procedencia | Ligazóns a nodos MSL e á vista; cadea ata N0 |

### 3.3 Agregación de producións por FOI

| Conxunto de valoracións V(f) | Estado agregado | Candidato (cand) | Admitido en M_cons |
|---|---|---|---|
| {E} | `ESTABLISHED` | Si | Si |
| {U} | `UNDETERMINED` | Non | — |
| {R} | `REFUTED` | Non | — |
| {E, U} | `CONFLICTING_PRODUCTIONS(E,U)` | Si | Non |
| {R, U} | `CONFLICTING_PRODUCTIONS(R,U)` | Non | — |
| {E, R} ou {E, R, U} | `CONTRADICTORY_PRODUCTIONS` | Si | Non |
| Calquera con C e con E | `CONFLICTING_EVIDENCE` | Si | Non |
| Calquera con C e sen E | `CONFLICTING_EVIDENCE` | Non | — |

`cand(f) ⇔ E ∈ V(f)`; `admit_cons(f) ⇔ V(f) = {E}`. O conflito consérvase sempre no estado agregado; nunca se resolve elixindo a valoración máis forte. (6.7.5, 6.7.7)

### 3.4 Ausencia fronte a negación

| Situación | Significado |
|---|---|
| Non existe FOI | O sistema non afirmou nada. **Non** equivale a negación |
| FOI con {R} | O sistema afirma a falsidade (require evidencia admisible e ScopeInspection, 6.5.1) |
| FOI con {U} | O sistema declara que non pode determinar |

As métricas tratan as tres situacións por separado (secc. 7.4).

---

## 4. FSK, FOI, FactAttributes e FactCorrespondence

### 4.1 FactSemanticKey (FSK)

```
FSK = (familia, versión semántica, argumentos primarios P)
P   = (D, R)      D: parte discriminante; R: parte residual (pode ser baleira)
```

- A FSK **non** contén posicións nin o suxeito. O suxeito entra no FOI. (6.7.2, 6.7.7)
- A **versión semántica** = versión do esquema do tipo de feito + versión do perfil de normalización de argumentos. Non inclúe versións de parser, adaptador nin extractor. (6.7.2)
- Os argumentos que nomean entidades son **RefExpr**. A resolución cara a unha declaración concreta é unha relación separada (`RESOLVES_TO_INTERNAL`, N8). (6.7.3)
- Os **atributos secundarios non forman parte da FSK** (6.7.7, que rexeita a versión 6.7.6).

### 4.2 FactOccurrenceId (FOI)

```
FOI = (AnalysisRunId, FSK, SubjectLocator)
```

- Dúas aparicións coa mesma FSK e suxeitos distintos son FOI distintos.
- Varias producións co mesmo FOI agréganse (secc. 3.3).

### 4.3 FactCorrespondence (entre análises ou snapshots)

| Nivel | Condición | Estado |
|---|---|---|
| `SAME` | Mesma FSK; suxeitos `IDENTICAL_UNIT` ou `UNIQUE_CONTENT_MATCH` | PROVISIONAL |
| `SAME_MOVED` | Mesma FSK; suxeito `MOVED` | PROVISIONAL |
| `CHANGED` | Suxeitos correspondentes; FSK distinta da mesma familia | PROVISIONAL |
| `AMBIGUOUS` | Varios candidatos | PROVISIONAL |
| `NONE` | Sen candidatos | PROVISIONAL |

- Un renomeamento só se rexistra como `RENAMED_CANDIDATE`, nunca como identidade.
- Non se promete estabilidade entre snapshots máis aló destas regras.
- Entre versións semánticas só se relaciona mediante unha táboa de migración explícita.

### 4.4 FactAttributes e AttributeAssessment

**Entradas de atributo** (por intervalo de aparición canónico, secc. 5):

| Estado da entrada | Significado |
|---|---|
| `KNOWN(valor)` | Observada e interpretada |
| `OPAQUE(motivo)` | Observada, valor non interpretable |
| `ENTRY_FAILED(diagnóstico)` | Erro ao procesar a aparición |

**Cobertura dun atributo** (por produción):

| Estado | Significado |
|---|---|
| `COMPLETE` | Analizouse todo o suxeito para este atributo |
| `PARTIAL(intervalos non analizados)` | Análise parcial; os intervalos non analizados están listados |
| `NOT_SUPPORTED` | O extractor non produce este atributo (capacidade declarada e versionada) |
| `NOT_ATTEMPTED` | A canle non executou a extracción |
| `FAILED(diagnóstico)` | Erro de extracción |

**Agregación por FOI:**
- os intervalos analizados son a unión dos das producións;
- `COMPLETE` se a unión cobre o suxeito;
- se dúas producións observan selectores distintos no mesmo intervalo → `ATTRIBUTE_CONFLICT` na entrada;
- se unha produción declara `COMPLETE` e outra achega unha entrada que a primeira non ten → `ATTRIBUTE_CONFLICT(coverage_claim)`.

Cada entrada agregada conserva a lista de (FactProduction, vista orixe, intervalo na vista, cadea de mapas).

**Completitude derivada** (USES, DEFINES):

| SelectorSet | Completitude |
|---|---|
| Contén `WHOLE` | `FULL` |
| Só selectores coñecidos, sen `WHOLE` | `PARTIAL` |
| Coñecidos + algún `OPAQUE`, sen `WHOLE` | `UNKNOWN_WITH_KNOWN_PART` |
| Só `OPAQUE` | `UNKNOWN` |

**AttributeAssessment por entrada** (aliñada por InstancePos, secc. 5):

| Resultado | Condición | Erro? |
|---|---|---|
| `EXACT` | Igual ao golden | Non |
| `CONSERVATIVE` | Produción `OPAQUE`; golden concreto | Non |
| `WRONG` | Concreto ≠ concreto | Si |
| `UNVERIFIABLE_MORE_SPECIFIC` | Produción concreta; golden `OPAQUE` | Non avaliable; adxudicación |
| `MISSING_ENTRY` | Ver condicións abaixo | Si |
| `EXTRA_ENTRY` | Entrada producida sen golden, cando o golden marca o conxunto como completo | Si |
| `UNREVIEWED_ENTRY` | Entrada producida sen golden, cando o golden non o marca completo | Non; adxudicación |
| `OVERCLAIM` | Completitude derivada máis forte ca a golden | Si |
| `CONFLICTED` | Entrada con `ATTRIBUTE_CONFLICT` | Diagnóstico |
| `NOT_EVALUABLE_ENTRY` | Intervalo non analizado ou aliñamento ambiguo | Non |
| `NOT_EVALUATED` | Atributo `NOT_SUPPORTED` ou `NOT_ATTEMPTED` | Non |
| `EXTRACTION_FAILED` | `FAILED` ou `ENTRY_FAILED` | Erro da ferramenta, non FP/FN |

**`MISSING_ENTRY`** require: (1) o intervalo da entrada golden está dentro da unión analizada; (2) ningunha produción ten `FAILED` ou `ENTRY_FAILED` que o cubra; (3) aliñamento non ambiguo. (6.7.8)

---

## 5. Modelo de coordenadas e procedencia

### 5.1 Posicións

| Posición | Campos |
|---|---|
| **SourcePos** (física, sen instancia) | Identidade lóxica da unidade; H-SOURCE-BYTES da versión; contexto de descodificación (CCSID declarado, hipótese de descodificación, conversor e versión); ordinal de rexistro R; intervalo en bytes [B₀, B₁) de R1; intervalo en caracteres [C₀, C₁) de R2; intervalo de columnas RPG [K₀, K₁) cando aplica |
| **InstancePos** | SourcePos + UnitInstancePath |

- Unha aparición que ocupa varios rexistros é unha **lista ordenada de segmentos**.
- As columnas K defínense en fixed e en limitado por columnas. En DBCS a relación B↔K é **PV** (P-IR-13).
- Unha posición pode ser **imprecisa**: intervalo mínimo garantido + motivo (`DBCS_SHIFT`, `SUBSTITUTION`, `ADAPTER_TRANSFORM_NONINVERTIBLE`, `CONTINUATION_JOIN`) + sistema onde se perdeu a precisión. Nunca se substitúe por un punto. (6.6.3)
- Hipótese **H-COORD-1** (PV): en SBCS, con CCSID coñecido e sen substitucións, B↔C é 1:1. Debe comprobarse rexistro a rexistro (6.6.5).

### 5.2 Mapas

| Mapa | Tipo | Condición |
|---|---|---|
| φ_V: vista do parser → X (fluxo expandido) ∪ {SYNTH} | Función **só se a procedencia é única** | Se o adaptador une ou transforma de forma non invertible, o resultado é un intervalo impreciso |
| ψ: X → InstancePos ∪ {SYNTH(causa)} | Función | Cada rexistro expandido ten unha única orixe (contrato IN-EXP, 6.7.3) |
| ψ ∘ φ_V | Función cando φ_V e ψ dan unha orixe única; se non, intervalo impreciso | — |
| ρ: SourcePos → {InstancePos} | **Relación 1:N** | Un membro incluído N veces ten N instancias |

A notación `M_XV⁻¹` da 6.7.8 queda retirada (REJECT).

### 5.3 Aliñamento

| Situación | Resultado |
|---|---|
| Observación con instancia (IN-EXP, vista expandida) | ψ ∘ φ_V → InstancePos única ou intervalo impreciso |
| Observación sen instancia | ρ → N InstancePos. N = 1 → única. N > 1 → desambiguación pola instancia do SubjectLocator do FOI; se non hai → `ALIGNMENT_AMBIGUOUS` |
| Contextos de descodificación distintos | Aliñar por bytes B; se falta B → `ALIGNMENT_AMBIGUOUS` |
| Intervalo impreciso que solapa varias entradas | `ALIGNMENT_AMBIGUOUS` |

`ALIGNMENT_AMBIGUOUS` produce `NOT_EVALUABLE_ENTRY`.

### 5.4 Modos de entrada para candidatos a parser

| Modo | Contido | Uso |
|---|---|---|
| **IN-ORIG** | Texto orixinal da unidade principal e resolvedor que serve as unidades incluídas tal cal | Tratamento nativo de directivas, copias e modos |
| **IN-EXP** | Vista sintética propia: directivas condicionais e ramas `INACTIVE` → rexistros en branco da mesma lonxitude; `/COPY` substituída polos rexistros da unidade; marcadores `**FREE` e `**END-FREE` inseridos segundo o Apéndice E (CD 7.2, Programmer's Guide; vixencia 7.4/7.5 INF) | Parser illado do preprocesamento |

**Hipóteses de IN-EXP (PV):** H1 equivalencia coa expansión do compilador; H2 aceptación de `**FREE`/`**END-FREE` por cada candidato; H3 o branqueo non altera a análise das liñas seguintes. Os resultados de IN-ORIG e IN-EXP non se mesturan.

---

## 6. GOLD-FULL: GP, GN, GU e EXHAUSTIVE

### 6.1 Obxectos

| Obxecto | Definición |
|---|---|
| **GOLD-FULL** | Golden do fonte orixinal completo: slots GP, GN e GU en todas as rexións onde se pode establecer a verdade, máis a lista de rexións NRT |
| **NRT** | Rexións sen verdade de referencia: non se avalían; infórmase o número de feitos producidos |
| **GOLD-COND** | Derivado de GOLD-FULL por execución: slots que non tocan rexións onde H0 fallou nin as súas zonas sen resincronizar no nivel requirido |
| Goldens de etapa | G-N2, G-N3, G-BOUND, G-MSL-min, G-FACT |

### 6.2 Slots

- **Slot** = (contedor, familia, D).
- **Capacidade:** GP = 1; GN e GU = ∞ (non hai competencia: cada candidato que os viola é un erro). (6.7.5)
- As anotacións refírense a localizadores físicos, nunca a NodeId.

### 6.3 Semántica

| Anotación | Afirmación sobre a verdade | Saída correcta |
|---|---|---|
| GP(k, P) | Verdadeiro: a clave k ten os primarios P | E con P |
| GN(π) | Falso para toda clave que encaixe no patrón π | Non E (R correcto; U aceptable) |
| GU(k) | Non determinable co input | U (nin E nin R) |
| EXHAUSTIVE(c, fam) | As claves non anotadas de (c, fam) son falsas | Igual que GN para esas claves |
| CONFLICTED_SLOT(k) | Conflito de anotación sen adxudicar | Excluído das métricas |

Os patróns GN avalíanse sobre o **esquema de valores primarios** de cada ficha (secc. 13.3). GN de alcance amplo: p. ex. `GN(S, CALL_SITE, *)`, `GN(instrucións de P, DEFINES, entidade = X)`.

### 6.4 Precedencia (6.7.7)

GN e GU non están nunha relación de forza: GN di que se **sabe** que é falso; GU, que **non se pode saber**. Un GU explícito sobre k actúa como **excepción por especificidade** a un patrón GN amplo.

| Combinación | Resultado | Regra |
|---|---|---|
| GP(k,P) + GN(π) con (k,P) ∈ π | **Rexeitar o golden** | I1 |
| GP(k,P) + GN(π) co mesmo contedor e valores de π disxuntos de P | Válido | I2 |
| Dous GP coa mesma clave, cardinalidade 1, P distintos | **Rexeitar** | I3 |
| Dous GP co mesmo (contedor, familia, D) | **Rexeitar** (unicidade do discriminador) | I3 |
| GP(k) + GU(k) | **Rexeitar** | I4 |
| GN(π) amplo + GU(k), k ∈ π | Válido; GU é excepción | I5 |
| GU(k) + GN totalmente instanciado en k | **Rexeitar** | I9 |
| Incoherencia entre familias segundo dependencias declaradas nas fichas | `CONFLICTED_SLOT` | I6 |
| Desacordo entre anotadoras | `CONFLICTED_SLOT` ata adxudicar | I7 |
| EXHAUSTIVE + GU interno | Válido; o GU non recibe GN implícito | I8 |
| GN(π₁) ⊆ GN(π₂); GN dentro de EXHAUSTIVE | Válido; aviso de redundancia | — |

### 6.5 Validador

```
para cada GN π:
   para cada GP(k,P): se encaixa(π,k,P)        → REXEITAR(I1)
   para cada GU(k):   se π instancia exactamente k → REXEITAR(I9)
                      se encaixa(π,k)             → π.excepcións += k
   para cada GN π' ≠ π: se π ⊆ π'                 → AVISO(redundancia)
para cada (contedor, familia, D): se |GP| > 1      → REXEITAR(I3)
para cada EXHAUSTIVE(c,fam):
   GN_implícito = claves(c,fam) − {GP, GU, GN explícitas, CONFLICTED_SLOT}
```

---

## 7. Emparellamento e métricas

### 7.1 Arestas candidato → GP (6.7.9)

| Aresta | Condición (mesma familia) |
|---|---|
| EXACT | cont(f) = c(g); ℓ(f) ≡ λ(g) despois de normalizar trivia (brancos e comentarios nos extremos); D(f) = D(g); R(f) = R(g) |
| LOC | cont(f) = c(g); ℓ(f) ≢ λ(g); D(f) = D(g); R(f) = R(g) |
| ARG | cont(f) = c(g); D(f) = D(g); R(f) ≠ R(g) |
| ningunha | cont(f) indefinido → **erro de fronteira** |

Familias con R baleira (USES, DEFINES) **non teñen ARG**.

### 7.2 Proposición do bosque de estrelas (INF formal, 6.7.9)

Se o golden satisfai I3 e a unicidade de D, cada candidato ten como moito unha aresta a un GP:
1. toda aresta require cont(f) = c(g), e cont(f) é único ou indefinido;
2. toda aresta require D(f) = D(g);
3. existe como moito un GP por (contedor, familia, D).

### 7.3 Emparellamento métrico (alternativa A)

- **Só participan EXACT e LOC.** ARG é un diagnóstico de substitución independente.
- **M_cons:** admite candidatos con `admit_cons`. En cada estrela elixe un EXACT; se non hai, un LOC.
- **M_any:** admite todos os candidatos. Mesma regra.
- **Desempate:** só entre varios LOC do mesmo slot; orde canónica (SubjectLocator, serialización da FSK). As contas non dependen do desempate; infórmase `label_ambiguity`.
- **Diagnóstico ARG:** para cada GP sen EXACT/LOC na solución, se ten ≥ 1 candidato ARG → slot `SUBSTITUTED`, un ARG `SUBSTITUTION` (desempate canónico), o resto `FP_EXCESS`.

### 7.4 Clasificación

**Clasificación métrica de candidatos** (exclusiva, por solución):

| Etiqueta métrica | Condición |
|---|---|
| `HIT` | Emparellado (EXACT/LOC) |
| `NOT_ADMITTED` | Só en M_cons: candidato non admitido e sen ningún sinalizador de erro |
| `FP` | Calquera sinalizador de erro activo (táboa seguinte), ou SUBSTITUTION, FP_EXCESS ou FP_UNSLOTTED |
| `UNREVIEWED` | Sen aresta, contedor non exhaustivo, sen sinalizadores de erro |

**Sinalizadores de diagnóstico** (ortogonais; un candidato pode ter varios):

| Sinalizador | Condición |
|---|---|
| `BOUNDARY_ERROR` | cont(f) indefinido |
| `GN_VIOLATION` | Encaixa nun patrón GN (con cont(f) indefinido, avalíase o patrón para cada instrución cuxa cabeza contén ℓ(f)) |
| `GU_VIOLATION` | Establece unha clave GU |
| `SUBSTITUTION` | ARG elixido para un GP sen E/L |
| `FP_EXCESS` | Aresta só a un slot xa ocupado |
| `FP_UNSLOTTED` | Sen aresta, contedor `EXHAUSTIVE` |
| `CONFLICT` / `CONTRADICTION` | Estado agregado non puro |

**Regra:** un candidato con calquera sinalizador de erro (`BOUNDARY_ERROR`, `GN_VIOLATION`, `GU_VIOLATION`) **non participa** no emparellamento e conta **unha** vez como FP, aínda que teña varios sinalizadores. Os sinalizadores cóntanse por separado nos informes de diagnóstico. Isto mantén o diagnóstico de fronteira visible cando tamén hai unha violación GN. (Corrección v0.1 sobre a precedencia exclusiva da 6.7.9.)

**Slots GP** (exclusiva, por solución): `HIT`, `SUBSTITUTED`, `MISSED_UNDETERMINED` (FOI con {U}), `MISSED_REFUTED` (FOI con {R}), `MISSED_ABSENT`.

### 7.5 Métricas

Sexa **E** = número de FOI con `cand` (inclúe en conflito, con erro de fronteira, violacións e `UNREVIEWED`).

| Métrica | Fórmula | Uso |
|---|---|---|
| TP_cons | Nº de GP `HIT` en M_cons | Decisión |
| TP_any | Nº de GP `HIT` en M_any | Diagnóstico |
| P_cons | TP_cons / E | Decisión (conservadora) |
| R_cons | TP_cons / \|GP\| | Decisión |
| P_any, R_any | TP_any / E; TP_any / \|GP\| | Diagnóstico (non conservadora) |
| FP | Nº de candidatos con etiqueta métrica `FP` | — |
| FN_cons | \|GP\| − TP_cons | — |
| Rexeitamento de GN | 1 − (GN violados / \|GN\|) | — |
| Exactitude de GU | GU con U / \|GU\| | — |
| Erro forte GU | GU establecidos / \|GU\| | — |
| Localización | HIT por EXACT / HIT | — |
| HIT_CLEAN, HIT_ATTR_ERROR, HIT_ATTR_UNRESOLVED | Secc. 8.2 | Decisión (atributos) |

- **Denominador cero** → métrica "non definida". Nunca se substitúe por 0 ou 1.
- **Os GU nunca entran no denominador do recall.**
- **Informe de diferenzas M_cons vs M_any:** slots emparellados só en M_any; slots con candidatos distintos; candidatos con etiquetas distintas; `label_ambiguity`.
- **Propiedade (INF):** TP_any ≥ TP_cons; ningún slot conta máis dun TP en cada solución.

### 7.6 Cotas con UNREVIEWED

| Cota | Fórmula | Garantía |
|---|---|---|
| P_min | TP_cons / E | Incondicional co golden conxelado |
| R_min | TP_cons / \|GP\| | Incondicional |
| P_max | (TP_cons + M_U) / E | **Condicional** a A-SLOT e C-POT |
| R_max | (TP_cons + M_e + N_n) / (\|GP\| + N_n) | **Condicional** a A-SLOT e C-POT |

- M_U: emparellamento máximo dos U consistentes nun grafo auxiliar con arestas `POTENTIAL` a GP non emparellados e a slots novos hipotéticos (A-SLOT).
- **A-SLOT** (PROVISIONAL): un slot novo defínese aplicando a ficha ao candidato; os U co mesmo slot hipotético compiten.
- **C-POT** (PROVISIONAL): toda correspondencia que faría a adxudicación existe como aresta `POTENTIAL`.
- Condicións V1–V6 (6.7.4): FOI deduplicados; capacidade 1; regras de arestas versionadas; A-SLOT; golden conxelado; sen U en contedores exhaustivos.
- **As decisións requiren U = 0 nas familias decisivas.** As cotas só priorizan a adxudicación.

---

## 8. Cobertura, abstención e clasificación dos resultados

### 8.1 Tres coberturas

| Cobertura | Definición |
|---|---|
| Física | Todos os rexistros e bytes relevantes contabilizados nunha clase (token, campo, comentario, branco, directiva, datos, rexión opaca ou de erro). **Non** mide a precisión das coordenadas |
| Sintáctica | % de instrucións do subconxunto representadas como nodos MSL tipados |
| De feitos | Métricas da secc. 7 por familia |

### 8.2 Clasificación dun HIT por atributos

| Clase | Condición |
|---|---|
| `HIT_CLEAN` | Todos os atributos avaliables con cobertura agregada `COMPLETE`; todas as entradas `EXACT` ou `CONSERVATIVE` |
| `HIT_ATTR_ERROR` | Algunha entrada `WRONG`, `MISSING_ENTRY`, `EXTRA_ENTRY` ou `OVERCLAIM` |
| `HIT_ATTR_UNRESOLVED` | Sen erros, pero con algún `UNVERIFIABLE_MORE_SPECIFIC`, `CONFLICTED`, `NOT_EVALUABLE_ENTRY`, `NOT_EVALUATED`, `EXTRACTION_FAILED` ou `ALIGNMENT_AMBIGUOUS` |

### 8.3 Abstención e rexións non analizadas

- Unha rexión non analizada ten un **perfil de efectos** (familias directas; efectos sobre datos, control, indicadores, estado de ficheiros e chamadas), **máximo por defecto** e só reducido por regra documentada. (6.6.2)
- Unha afirmación queda afectada se o seu conxunto de dependencias intersecta o perfil dunha rexión do seu ámbito.
- `UnsupportedNode` conserva os campos posicionais recoñecidos. Os feitos dependentes da semántica descoñecida quedan `UNDETERMINED`.

---

## 9. Modelo de estruturas RPG: S6, S6b e S11

### 9.1 Pilas

| Pila | Contido | Elementos que a modifican | Espazo sintáctico |
|---|---|---|---|
| **S6** | Pila única de marcos tipados: PROC, ON_EXIT, DS (aniñables), PR, PI, ENUM | Fixed: P-spec B/E; D-spec DS/PR/PI e a súa terminación implícita (**PV**). Free: `DCL-PROC`/`END-PROC`, `DCL-DS`/`END-DS`, `DCL-PR`/`END-PR`, `DCL-PI`/`END-PI`, `DCL-ENUM`/`END-ENUM`, formas dunha liña, `ON-EXIT` | Declarativo |
| **S6b** | Subrutina aberta | BEGSR, ENDSR | Opcodes de cálculo |
| **S11** | Grupos de control estruturado | Táboa 9.2 | Opcodes de cálculo |

- DS aniñadas: CD (What's New since 7.2). `DCL-ENUM`: posterior a 7.5 con PTF; dispoñibilidade en 7.4 **PV**.
- S6 é unha pila única porque a orde relativa dos marcos forma parte do estado.

### 9.2 Táboa S11

| Grupo | Aperturas | Ramas | Peche específico | END (só fixed) |
|---|---|---|---|---|
| IF | IF, IFxx (+ ANDxx/ORxx) | ELSEIF, ELSE | ENDIF | Si |
| DO_FAMILY | DO, DOU, DOUxx, DOW, DOWxx | — | ENDDO | Si |
| FOR_FAMILY | FOR, FOR-EACH | — | ENDFOR | FOR: si; FOR-EACH: **PV** (P-LAB-END) |
| SELECT | SELECT | WHEN, WHENxx, WHEN-IN, WHEN-IS, OTHER | ENDSL | Si |
| CAS | CASxx (só fixed) | CASxx sucesivos | ENDCS | Si |
| MONITOR | MONITOR | ON-ERROR, ON-EXCP | ENDMON | **PV** → `UNCERTAIN` |

**Fontes:**
- 7.4 (CD, Structured Programming Operations): os grupos aniñados deben estar completamente contidos no exterior; un grupo non pode partirse entre cálculos de detalle, total e subrutina; profundidade máxima 100; FOR-EACH péchase con ENDFOR; DOW/DOWxx procesan o grupo cero ou máis veces; DOU/DOUxx, unha ou máis; ELSEIF é a combinación de ELSE e IF.
- Un ENDyy usado cun grupo distinto produce un erro de compilación (CD 7.1; vixencia 7.4/7.5 INF).
- Lista de grupos pechables por END: CD-R por release (referencias achegadas); verificado propio só 7.3 ("calquera operación estruturada") e RDi 9.6 (lista sen MONITOR).
- **Contradición:** en 7.4, MONITOR figura entre as operacións que, cun ENDyy, delimitan un grupo estruturado, mentres que a lista de END consultada non o inclúe → **PV** (P-LAB-END).
- END en free: non aceptado (CD-R 7.5).
- CASxx non ten forma free (CD 7.1; vixencia INF).
- WHEN-IN/WHEN-IS: PTF posterior a 7.5 (CD); dispoñibilidade en 7.4 **PV**.
- FOR-EACH: base en 7.5; en 7.3 e 7.4 cun PTF de compilación da segunda metade de 2020 (CD, What's New in 7.5). **Número de PTF: PV.** O recoñecemento sintáctico é incondicional; a dispoñibilidade no compilador concreto é un atributo do perfil de capacidades.

### 9.3 Transicións

- Un peche específico require exactamente o seu tipo na cima; se non → `TRANSITION_INVALID` e S11 = `INVALID`.
- END en fixed: pop só se a cima é dun tipo admitido. Con MONITOR na cima → `UNCERTAIN` (nin pop nin `INVALID`).
- END en free → `INVALID_SYNTAX_FREE`.
- ENDSR ou fin de procedemento con S11 non baleira → `TRANSITION_INVALID` (un grupo non pode partirse: CD 7.4 para subrutinas; INF para procedementos).

### 9.4 Clasificación de opcodes e elementos descoñecidos

| Clase | Efecto |
|---|---|
| `KNOWN_NONSTRUCTURAL` | Ningún sobre as pilas |
| `KNOWN_STRUCTURAL_MVP` (IF/IFxx, ELSEIF, ELSE, ENDIF, DOW/DOWxx, ENDDO, BEGSR, ENDSR) | Transición; feitos |
| `KNOWN_STRUCTURAL_OUTSIDE_MVP` (SELECT…, CASxx, DO/DOU, FOR, FOR-EACH, MONITOR…) | Transición; só `UnsupportedNode` con papel estrutural |
| `UNKNOWN` | Ver táboa seguinte |

| Elemento descoñecido | Pilas que pasan a `UNCERTAIN` |
|---|---|
| Opcode descoñecido nunha instrución de cálculo | S11 e S6b |
| Instrución free que empeza por `DCL-`/`END-` descoñecido | S6 |
| D-spec ou P-spec con entrada posicional non recoñecida | S6 |
| Tipo de especificación descoñecido (col. 6) | S6, S6b e S11 |
| Instrución free que empeza por un nome con S6 `UNCERTAIN` | Clasificación `UNDECIDED` → S6, S6b e S11 |

Un opcode descoñecido **nunca** se asume non estrutural.

### 9.5 Feitos bloqueados

| Estado | Feitos |
|---|---|
| S11 `UNCERTAIN`/`INVALID` | CONDITIONED_BY estruturado; rama máis interna |
| S6b `UNCERTAIN`/`INVALID` | Áncora SUBR do NodeLocator → `UNKNOWN_ANCHOR` |
| S6 `UNCERTAIN`/`INVALID` | Ámbito léxico das referencias seguintes (`UNKNOWN`), DECL e todo L-SEM |

Os feitos bloqueados quedan `UNDETERMINED` co motivo `STRUCTURE_UNCERTAIN`.

---

## 10. Recuperación estrutural e SOURCE_VALIDITY

### 10.1 SOURCE_VALIDITY

As regras IBM usadas para recuperar estado describen programas **válidos**. Por iso:

| Valor | Condición |
|---|---|
| `EVIDENCED` | Existe un obxecto compilado con correspondencia **demostrada** coa versión exacta do fonte (H-SOURCE-BYTES; dimensións D1–D5 da 6.3.1 consistentes). Un obxecto sen esa correspondencia **non** basta |
| `ASSUMED` | Calquera outro caso (corpus ILL, fonte sen obxecto, correspondencia non demostrada) |

**Efecto epistémico:** os feitos producidos despois dunha recuperación levan a **condición** `SOURCE_VALIDITY` (capa F de 6.5). Cando é `ASSUMED`:
- a valoración é ESTABLISHED **condicionada**, non incondicional;
- as métricas infórmanse "baixo SOURCE_VALIDITY = ASSUMED";
- as consultas que pidan feitos incondicionais exclúenos.

### 10.2 Regra anticircular

Unha áncora só pode recuperar a pila X se o seu recoñecemento **non depende** do estado de X. Os terminadores (ENDIF, ENDDO, ENDSL, ENDFOR, ENDMON, ENDCS, END, ENDSR, `END-PROC`, P-spec E) **non** recuperan a súa propia pila. Non hai recuperación retroactiva.

### 10.3 Áncoras

| Áncora | S11 | S6b | S6 | Base | Estado |
|---|---|---|---|---|---|
| BEGSR | := [] | — | — | Un grupo non pode partirse entre cálculos de detalle/total e de subrutina (CD 7.4) | **ADOPT** (cond. SOURCE_VALIDITY) |
| BEGSR para S6b | — | := [SR] | — | Require subrutinas non aniñadas: sen documentación (P-LAB-NEST) | **PROVISIONAL** — non recupera mentres P-LAB-NEST siga aberto |
| ENDSR | := [] | **Non** | — | CD 7.4 para S11 | S11: ADOPT (cond.); S6b: REJECT |
| P-spec B (posicional) | := [] | := [] | := [PROC] | Orde do subprocedemento (CD 7.1; vixencia INF) | **PROVISIONAL** |
| `DCL-PROC` (require S5a fiable) | := [] | := [] | := [PROC] | Igual; peche de bloques free antes de `DCL-PROC` sen documentar | **PROVISIONAL** |
| P-spec E / `END-PROC` | := [] | := [] | **Non** | Igual | S11/S6b: PROVISIONAL; S6: REJECT |
| Terminadores da propia pila | — | — | — | — | **REJECT** |

### 10.4 Consecuencias

| Situación | Feitos dependentes |
|---|---|
| Pila `UNCERTAIN`/`INVALID` | `UNDETERMINED` (`STRUCTURE_UNCERTAIN`) |
| Recuperada por áncora ADOPT | Producidos coa condición `SOURCE_VALIDITY` |
| Recuperada por áncora PROVISIONAL | `UNDETERMINED` (`RECOVERY_RULE_PENDING(regra)`); garda **feitos sombra** como diagnóstico |
| Sen áncora ata o fin da unidade | `UNDETERMINED`; a rexión infórmase |

### 10.5 Máquina de estados (resumo)

```
para cada pila X ∈ {S6, S6b, S11}: estado(X) ∈ {RELIABLE, UNCERTAIN, INVALID}

instrución i:
  esp = espazo(i)                     # declarativo / opcode / descoñecido / UNDECIDED
  se esp ∈ {descoñecido, UNDECIDED}  → marcar pilas segundo 9.4
  senón se elemento(i) descoñecido   → marcar as pilas do seu espazo
  senón para cada pila X que modifica:
        se estado(X) = RELIABLE: aplicar transición; inválida → INVALID
        se non: non aplicar
  se i é áncora válida para X (10.3, sen dependencia de X):
        ADOPT       → reiniciar X; RELIABLE (condición SOURCE_VALIDITY)
        PROVISIONAL → non reiniciar; producir feitos sombra
  producir só feitos cuxas pilas de dependencia están RELIABLE
```

---

## 11. Resolución de símbolos e dependencias

### 11.1 Regras de ámbito

| Regra | Estado |
|---|---|
| Os elementos definidos nun subprocedemento son locais; unha local co mesmo nome ca unha global prevalece dentro do subprocedemento | CD-R 7.4/7.5 (referencia achegada); verificado propio 7.2 |
| Subrutinas e etiquetas só se coñecen no procedemento onde se definen | CD-R 7.4/7.5; verificado 7.2 |
| Campos de especificacións de entrada e saída sempre globais | CD-R 7.4/7.5; verificado 7.2 |
| KLIST/PLIST globais usan campos globais; as locais usan o local se existe | CD-R 7.4/7.5; verificado 7.1 |
| Dependencia da orde das declaracións | **PV** (P-DOC-SCOPE, P-LAB-ORDER) |

### 11.2 Contexto de referencia (RC)

Datos conservados:
1. localizador da referencia;
2. nome escrito e normalizado, e cadea de cualificación;
3. clase esperada;
4. cadea de ámbitos;
5. contexto especial (especificación de E/S; KLIST/PLIST global ou local);
6. Cand(RC): localizadores e FSK de DECL das candidatas;
7. versión das regras de visibilidade;
8. posición relativa ás declaracións;
9. Res(RC) e o seu estado;
10. tipos de contaminación.

### 11.3 Candidatas e resolución

- **Cand(RC):** declaracións visibles e compatibles despois da ocultación.
- **Res(RC)** ∈ {`UNIQUE(d)`, `AMBIGUOUS(D, motivo)`, `NONE`, `UNKNOWN(motivo)`}.
- Motivos de `AMBIGUOUS`: `RULE_GAP`, `IMPLICIT_EXTERNAL_CANDIDATES`, `MULTIPLE_VISIBLE`. Forma (6.5.1): `FINITE_SET` ou `OPEN_WITH_CANDIDATES`.

### 11.4 Orde das declaracións

- **`order_hypothesis`** é só un metadato de investigación e **nunca autoriza unha resolución**. Valores: `LIKE_FORWARD_REPORTED`, `EXTERNAL_DERIVED_MUST_PRECEDE_REPORTED` (fonte secundaria: foro RPG400-L, decembro de 2025).
- Se unha candidata, ou unha aresta de dependencia necesaria, apunta a unha declaración **textualmente posterior** á referencia → **Res = `UNKNOWN(order_rule_pending)`**, para calquera clase de dependencia.
- Os slots que requiren esa resolución son **GU** (motivo `ORDER_RULE_PENDING`).
- Os resultados de P-LAB-ORDER pechan só a clase ensaiada; non se extrapolan entre clases nin entre releases.

---

## 12. Contaminación e consumes

### 12.1 Clases de diferenza entre declaracións

| Clase | Exemplos | Efecto |
|---|---|---|
| `RESOLUTION` | Nome, clase, ámbito, presenza, QUALIFIED, TEMPLATE, LIKEFILE, EXPORT/IMPORT, PREFIX, destino de LIKEDS/LIKEREC/EXTNAME | Conxunto de candidatas |
| `SHAPE` | DIM, LIKE, tipo, lonxitude, OVERLAY, POS | Interpretación de selectores e familias dependentes da forma |
| `VALUE` | INZ, valor de CONST | Familias de valores (ningunha no MVP) |
| `SYNTACTIC_ONLY` | Maiúsculas, orde de palabras clave, formato, comentarios, continuacións | Ningún |

### 12.2 Propagación por dependencia

| Dependencia | Tipo propagado | Destino |
|---|---|---|
| `LIKE(x)` | SHAPE | *d* |
| `LIKEDS(ds)` | RESOLUTION (só `d.*`) + SHAPE | `d.*` / *d* |
| `LIKEREC(fmt)`, `EXTNAME(f:fmt)` | RESOLUTION (subcampos; nomes globais se a DS non é QUALIFIED) + SHAPE | Subcampos implícitos |
| `PREFIX` | RESOLUTION | Nomes implícitos |
| `DIM(c)`, `LEN(c)`, `OVERLAY`, `POS` | SHAPE | *d* |
| `INZ(c)`, `CONST` | VALUE | *d* |
| Constante con nome en EXTPGM/EXTPROC | Ningún sobre a FSK; VALUE para N8 futuro | — |

Cálculo de punto fixo sobre o grafo de dependencias declarativas.

### 12.3 Regras

1. **Declaración contaminada:** a súa localización golden está nunha rexión diverxente, ou a DECL producida difire da golden, ou falta ou sobra.
2. **Referencia contaminada:** Cand_producido ≠ Cand_golden, ou algunha declaración de Cand_producido ∪ Cand_golden está contaminada (co tipo relevante).
3. **`consumes`** por ficha ⊆ {RESOLUTION, SHAPE, VALUE}. Un slot só queda non avaliable se a contaminación das súas referencias intersecta `consumes`.
4. Homónimos noutro ámbito con Cand igual e sen declaracións contaminadas: non se contaminan. Unha local que oculta unha global contaminada: non se contamina. Excepcións IBM (campos de E/S, KLIST/PLIST globais) codifícanse en Cand.
5. `AMBIGUOUS` igual nos dous lados (mesmo Cand e motivo) **non** é contaminación: é unha propiedade do código e o golden marca GU.

---

## 13. Condicións de avaliación e límites do MVP

### 13.1 Avaliacións

| Avaliación | Golden | Exclusións |
|---|---|---|
| **E-COND** (parser condicionado) | GOLD-COND | Slots en rexións non resincronizadas no nivel requirido pola súa ficha |
| **E-INT** (pipeline integral) | GOLD-FULL sen NRT | Ningunha. Atribución á primeira etapa que difire: `N0-N3`, `PARSER`, `ADAPTER`, `EXTRACTOR`, `GOLDEN`, `UNATTRIBUTABLE` |

**Niveis de resincronización (6.7.4–6.7.5):**

| Nivel | Estado |
|---|---|
| L-LEX | S1 orixe, S2 modo, S3 sección, S4a–d estado léxico (literais RPG e SQL, comentarios, bloque SQL fixed, DBCS), S10a detección da sección de datos |
| L-PRE | L-LEX + S5a/b instrución aberta e continuación, S6, S7 pila condicional, S8 defines, S9 inclusión |
| L-SYN | L-PRE + S11 + S6b |
| L-SEM | L-SYN + S12 declaracións por ámbito, S13 contorno de opcións de control (`ctl-opt`/H e `/SET`/`/RESTORE`), S10b interpretación da sección de datos |

- Resincronízase nunha fronteira de **G-BOUND** cando o vector do nivel coincide e a seguinte instrución golden aparece igual (confirmación non circular).
- Un slot é avaliable se o **nivel declarado pola súa ficha** está resincronizado. Nunca se presenta unha resincronización léxica como semántica.

### 13.2 Subconxunto de opcodes

CHAIN, READE, READ, SETLL, WRITE, UPDATE, EVAL, IF, ELSEIF, ELSE, ENDIF, DOW, ENDDO, SETON, SETOFF, EXSR, BEGSR, ENDSR, CALLP, CALL, PLIST, PARM, CALLB, RETURN.

As celas PV da táboa de opcodes (forma free, resultantes de READ, SETLL, WRITE e UPDATE, etc.) deben completarse desde a táboa de opcodes 7.4/7.5 antes de avaliar SETS_INDICATOR, IO_OPERATION e LOCK_RULE. Para CHAIN (CD 7.2; vixencia INF): resultante NR en 71–72, ER en 73–74, 75–76 en branco; en ficheiros de entrada non hai bloqueo e non se admite o extensor; en ficheiros de actualización hai bloqueo salvo co extensor N.

### 13.3 Fichas de familia (resumo)

| Familia | Suxeito | Card. | D | R | Atributos | consumes | Nivel |
|---|---|---|---|---|---|---|---|
| DECL.SYMBOL | Declaración | 1 | — | Nome, clase, tipo escrito, palabras clave en bruto, ámbito | — | — | L-PRE/L-SYN |
| DECL.FILE | F-spec / `dcl-f` | 1 | — | Nome, uso (`DEFAULTED` marcado), deseño, chave, dispositivo, EXTFILE/EXTMBR en bruto | — | — | L-SYN |
| ASSIGN | Instrución | 1 | — | Destino (entidade base), expresión canónica, semántica | Selectores do destino | RESOLUTION, SHAPE | L-SYN |
| DEFINES | Instrución | n | Entidade base | — | SelectorSet, completitude | RESOLUTION, SHAPE | L-SYN |
| USES | Instrución | n | Entidade base | — | SelectorSet | RESOLUTION, SHAPE | L-SYN |
| CALL_SITE (instrución) | Instrución | 1 | — | Mecanismo, forma, destino escrito, determinabilidade sintáctica, momentos de selección | — | RESOLUTION | L-SYN |
| CALL_SITE (expresión) | Instrución | n | Destino escrito + argumentos canónicos | Mecanismo, forma, determinabilidade, momentos | **OccurrenceSet** | RESOLUTION | L-SYN |
| IO_OPERATION | Instrución | 1 | — | Tipo, destino {FILE, RECORD_FORMAT}, argumento de busca, extensores | — | RESOLUTION | L-SYN |
| LOCK_EXPRESSION | Instrución de E/S | 1 | — | `EXPLICIT_NO_LOCK` / `NONE_EXPRESSED` | — | — | L-SYN |
| LOCK_RULE | Instrución de E/S | 1 | — | Función condicional documentada do uso do ficheiro | — | — | L-SYN |
| RECORD_LOCK_INTENT | Instrución de E/S | 1 | — | `LOCK` / `NO_LOCK` / `UNKNOWN` | — | RESOLUTION | **L-SEM** (N8 lixeiro) |
| SETS_INDICATOR | Instrución | n | (indicador, papel) | Efecto | — | — | L-SYN |
| CONDITIONED_BY | Instrución | ≤ 2 | Orixe (`FIXED`/`STRUCTURED`) | Papel (`THEN`, `ELSEIF`, `ELSE`, `DOW_BODY`) | Texto canónico, polaridade, `necessary_for_subject`, `sufficient_for_branch_entry` | — | L-SYN |
| INCLUDE_DIRECTIVE | Rexistro da directiva | 1 | — | Tipo, destino escrito, decisión L3 | — | — | L-PRE |

**Exclusións por ficha:**
- DEFINES: indicadores (→ SETS_INDICATOR); definicións implícitas por E/S (→ N8).
- USES: indicadores condicionantes das cols. 9–11 (→ CONDITIONED_BY).
- CONDITIONED_BY: DOU (→ LOOP_CONTROL, futura); SELECT, MONITOR e CASxx (fóra do MVP); a condición efectiva das ramas (N8, futura).

**CALL_SITE en expresións, chamadas repetidas (corrección v0.1, PROVISIONAL):**
- dúas chamadas co mesmo destino e argumentos na mesma instrución comparten D e, polo tanto, slot;
- en lugar de perder a multiplicidade, o FOI leva o atributo **OccurrenceSet**: unha entrada por intervalo de aparición, con procedencia;
- a multiplicidade avalíase como atributo (`MISSING_ENTRY`/`EXTRA_ENTRY`);
- a FSK segue sen posicións.

**Regras locais de CONDITIONED_BY:**

| Construción | Polaridade | necessary_for_subject | sufficient_for_branch_entry | Fonte |
|---|---|---|---|---|
| Condicionantes fixed | Por átomo (`N`) | Si | Si | Columnas: CD (6.6.1); semántica INF |
| IF/IFxx, THEN | TRUE | Si | Si | CD-R 7.4/7.5; verificado IFxx 7.3 |
| ELSE sen ELSEIF | NEGATED (cond. do IF) | Si | Si | CD-R 7.4/7.5 |
| ELSEIF | TRUE (cond. do ELSEIF) | Si | Non | CD-R 7.4/7.5; ELSE+IF: CD 7.4 |
| ELSE con ELSEIF | NEGATED (cond. do IF) | Si | Non | CD-R 7.4/7.5 |
| DOW/DOWxx, corpo | TRUE | Si, por iteración | Si, por entrada (dado que o control está na proba) | CD 7.4 (cero ou máis veces); páxina DOW CD-R 7.4/7.5 |

Non se afirma a execución da instrución suxeito (LEAVE, ITER, GOTO, RETURN, LEAVESR e excepcións) nin nada sobre as condicións exteriores.

### 13.4 Fóra do MVP

SQLRPGLE e V-SQL; RPG III; ciclo RPG; especificacións I/O como familias; DBCS; LOOP_CONTROL, STRUCTURAL_MEMBERSHIP e EFFECTIVE_BRANCH_CONDITION; resolución N8 (excepto RECORD_LOCK_INTENT).

---

## 14. Casos de validación

Ningún caso está executado. "Valida" indica a regra ou sección.

### 14.1 Métricas e identidade (M)

| ID | Caso | Esperado | Valida |
|---|---|---|---|
| M-01 | GP con 4 candidatos consistentes e 1 {E,U} (\|GP\|=5) | TP_cons=4, TP_any=5; P_cons=R_cons=0,8 | 3.3, 7.5 |
| M-02 | ARG nun GP (READ_NEXT vs READ_BY_KEY) | SUBSTITUTION; FP=1, FN=1 | 7.3 |
| M-03 | EXACT e ARG para o mesmo GP | HIT + FP_EXCESS; P=0,5, R=1 | 7.3 |
| M-04 | U con POTENTIAL a un GP non detectado | P/R_min=0,75; P/R_max=1,0 (condicional) | 7.6 |
| M-05 | USES con `EXHAUSTIVE` e entidade extra | FP_UNSLOTTED | 6.2, 7.4 |
| M-06 | Contedor exhaustivo e non exhaustivo | FP vs U; cotas | 7.6 |
| M-07 | U con POTENTIAL a dous GP; dous U a un GP | Cotas por emparellamento máximo | 7.6 |
| M-08 | Denominadores cero | "Non definida" | 7.5 |
| M-09 | GP e GN coa mesma clave e primarios | Rexeitamento I1 | 6.4 |
| M-10 | Dous EXACT e un LOC no mesmo GP | Os EXACT colapsan nun FOI; HIT + FP_EXCESS | 4.2, 7.3 |
| M-11 | Candidato con arestas a dous GP | Imposible pola proposición 7.2 (proba de invariante) | 7.2 |
| M-12 | Dous valores E para un slot de cardinalidade 1 | Un HIT ou ningún; FP_EXCESS/SUBSTITUTION | 7.3 |
| M-13 | Competencia de U por GP (POTENTIAL) | M_e por emparellamento máximo | 7.6 |
| M-14 | FOI {E,R,U} | `CONTRADICTORY`; NOT_ADMITTED en M_cons | 3.3 |
| M-15 | GP cuberto en M_any por un en conflito e en M_cons por un LOC consistente | Informe de diferenzas | 7.5 |
| M-16 | DEFINES OPAQUE fronte a golden INDEX(1) | `CONSERVATIVE` | 4.4 |
| M-17 | Tres LOC sen EXACT para un GP | 1 HIT, 2 FP_EXCESS; `label_ambiguity` | 7.3 |
| M-18 | Candidato GN_VIOLATION con aresta ARG | Non participa; GP `MISSED_ABSENT` | 7.4 |
| M-19 | Dúas producións, selectores distintos no mesmo intervalo | `ATTRIBUTE_CONFLICT` | 4.4 |
| M-20 | Golden OPAQUE, produción INDEX(1) | `UNVERIFIABLE_MORE_SPECIFIC` | 4.4 |
| M-21 | FOI {E,R} sobre un GP | NOT_ADMITTED (cons), HIT (any) | 3.3 |
| M-22 | Candidato que cobre dúas cabezas | `BOUNDARY_ERROR` → FP; os dous GP FN | 7.1, 7.4 |
| M-23 | Intervalo con comentario final | EXACT (trivia) | 7.1 |
| M-24 | Intervalo sen a última continuación | LOC | 7.1 |
| M-25 | Entrada golden nun intervalo non analizado | `NOT_EVALUABLE_ENTRY` | 4.4 |
| M-26 | Unha produción `COMPLETE` contradita por outra | `ATTRIBUTE_CONFLICT(coverage_claim)` | 4.4 |
| M-27 | Atributo `NOT_SUPPORTED` | `HIT_ATTR_UNRESOLVED` | 8.2 |
| M-28 | Mesma entrada en IN-ORIG e IN-EXP | Unha entrada, dúas procedencias | 5.3 |
| M-29 | Intervalo impreciso con dúas candidatas | `ALIGNMENT_AMBIGUOUS` | 5.3 |
| M-30 | USES con outra entidade | Sen ARG; U ou FP_UNSLOTTED | 7.1 |
| M-31 | SETS_INDICATOR con efecto distinto | ARG | 7.1 |
| M-32 | Erro de fronteira en conflito ({E,U}) | FP en M_cons e M_any | 7.4 |
| M-33 | Copia incluída dúas veces, observada unha | Desambiguación pola instancia do suxeito | 5.3 |
| M-34 | Contextos de descodificación distintos | Aliñamento por bytes | 5.3 |
| M-35 | Candidato con `BOUNDARY_ERROR` e `GN_VIOLATION` | Un FP; dous sinalizadores informados | 7.4 |
| M-36 | `x = f(a) + f(a)` | Un FOI CALL_SITE; OccurrenceSet con dúas entradas | 13.3 |

### 14.2 Golden (G)

| ID | Caso | Esperado | Valida |
|---|---|---|---|
| G-01 | GN(S, CALL_SITE, \*) + GP CALL_SITE en S | Rexeitamento I1 | 6.4 |
| G-02 | GP DYNAMIC + GN BOUND na mesma S | Válido (I2) | 6.4 |
| G-03 | GP RECORD_LOCK_INTENT sen GP IO_OPERATION | `CONFLICTED_SLOT` (I6) | 6.4 |
| G-04 | GU dentro dun GN amplo | Válido; excepción | 6.4 |
| G-05 | GU + GN instanciado na mesma clave | Rexeitamento I9 | 6.4 |
| G-06 | EXHAUSTIVE con GU interno | Sen GN implícito para o GU | 6.4 |
| G-07 | GN aniñados | Aviso de redundancia | 6.5 |
| G-08 | Dous GP CALL_SITE en expresión co mesmo D | Rexeitamento por unicidade de D (I3) | 6.4 |

### 14.3 Resincronización, estrutura e resolución (RS)

| ID | Caso | Esperado | Valida |
|---|---|---|---|
| RS-01 | Literal free non pechado polo noso pre-lexer | Non avaliable ata que S4a/S5a coincidan ou ata o fin | 13.1 |
| RS-02 | Peche de literal prematuro (`''`) | Resincronización no `;` común | 13.1 |
| RS-03 | Comentario SQL `/* */` non pechado | Resincronización ao pechar a instrución SQL | 13.1 |
| RS-04 | Liña `+` dun SQL fixed tratada como RPG | Resincronización en `/END-EXEC` (peche posicional, CD 7.2) | 13.1 |
| RS-05 | Continuación de palabra clave D non recoñecida | Seguinte especificación non continuación | 13.1 |
| RS-06 | Perda do `;` | Primeiro `;` común | 13.1 |
| RS-07 | `END-DS` non recoñecido | Ata igualar pilas ou ata o fin | 13.1 |
| RS-08 | `/DEFINE` omitido con `/IF` dependente | Fin da unidade se hai dependencia | 13.1 |
| RS-09 | `/ENDIF` mal emparellado | Fin da unidade | 13.1 |
| RS-10 | Copia aniñada resolta mal | Retorno ao nivel 1 se S6/S8 non cambian | 13.1 |
| RS-11 | Modo non restaurado tras unha copia `**FREE` | Fin da unidade incluínte | 13.1 |
| RS-12 | Shift-out sen shift-in (DBCS) | PV | 5.1 |
| RS-13 | ENDIF clasificado como comentario | L-SYN non recupera ata unha áncora | 9, 10 |
| RS-14 | `/SET DATFMT` non visto | Ningunha familia MVP afectada | 12 |
| RS-15 | `dcl-f` nunha rexión de erro | RECORD_LOCK_INTENT contaminado | 12 |
| RS-16 | ELSE perdido | L-SYN ata ENDIF con pila igual | 13.1 |
| RS-17a | Inicio de `**` mal detectado | L-LEX ata o fin | 13.1 |
| RS-17b | Bloque de datos asignado a unha matriz errónea | L-SEM contaminado para esa matriz | 13.1 |
| RS-18 | ELSE fóra dun IF | `TRANSITION_INVALID` | 9.3 |
| RS-19 | X global contaminado, X local en PROC(P) | Referencias locais non contaminadas | 12.3 |
| RS-20 | `**` sen nome asignado mal | L-SEM contaminado | 12 |
| RS-21 | Rexión con `/SET` diverxente | Ningunha familia MVP afectada | 12 |
| RS-22 | Instrución no corpo dun DOU | Sen slot CONDITIONED_BY (DOU excluído) | 13.3 |
| RS-23 | MONITOR aniñado mal emparellado | `TRANSITION_INVALID` | 9.3 |
| RS-24 | END fixed con MONITOR na cima | **`UNCERTAIN`** (P-LAB-END) | 9.3 |
| RS-25 | SELECT aniñado nun IF | Pila mantida | 9.2 |
| RS-26 | `d1 LIKE(x)` con x contaminado | d1 SHAPE; y non contaminado | 12.2 |
| RS-27 | Opcode descoñecido dentro dun IF | S11 e S6b `UNCERTAIN`; ENDIF non recupera | 9.4, 10.2 |
| RS-28 | IF aberto dentro dunha subrutina e ENDSR sen ENDIF | `TRANSITION_INVALID` (CD 7.4) | 9.3 |
| RS-29 | END fixed pechando FOR-EACH | PV (P-LAB-END) | 9.2 |
| RS-30 | `DCL-ENUM` non recoñecido | S6 `UNCERTAIN` | 9.4 |
| RS-31 | `d LIKEDS(ds)` con ds contaminada | `d.campo` RESOLUTION; y non | 12.2 |
| RS-32 | Diferenza só en INZ | VALUE; ningunha familia MVP | 12 |
| RS-33 | Referencia de saída a global contaminada con local homónima | Contaminada (excepción E/S) | 12.3 |
| RS-34 | Opcode descoñecido entre BEGSR e ENDSR | S11 recupérase en ENDSR/BEGSR seguinte (cond.); S6b non | 10.3 |
| RS-35 | `DCL-XYZ` descoñecido nun procedemento | S6 `UNCERTAIN`; non recupera en `END-PROC`; si no seguinte `DCL-PROC` (PROVISIONAL → sombra) | 10.3 |
| RS-36 | Instrución que empeza por un nome con S6 `UNCERTAIN` | `UNDECIDED` → tres pilas | 9.4 |
| RS-37 | ENDIF despois dun opcode descoñecido | Non recupera S11 | 10.2 |
| RS-38 | DS fixed seguida dunha D-spec standalone | Terminación implícita (PV) | 9.1 |
| RS-39 | ELSEIF nun IF fiable | Transición de rama; CONDITIONED_BY producido | 9.2, 13.3 |
| RS-40 | Incerteza no código principal sen procedementos posteriores | `UNCERTAIN` ata o fin | 10.4 |
| RS-41 | `LIKE(y)` antes da declaración de y | **`UNKNOWN(order_rule_pending)`** → GU | 11.4 |
| RS-42 | Subcampo de DS EXTNAME declarada despois | `UNKNOWN(order_rule_pending)` → GU | 11.4 |
| RS-43 | DIM contaminado en `arr` | USES/DEFINES de `arr` contaminados (SHAPE); CALL_SITE non | 12.3 |
| RS-44 | INZ diverxente | VALUE; ningunha familia MVP | 12 |
| RS-45 | Nome global posible desde EXTNAME | `OPEN_WITH_CANDIDATES` → GU | 11.3 |
| RS-46 | Opcode descoñecido nun IF do código principal e despois BEGSR | S11 recuperada (cond.); S6b non | 10.3 |
| RS-47 | ENDSR con S11 `UNCERTAIN` | S11 := [] (cond.); S6b sen recuperar | 10.3 |
| RS-48 | `DCL-DS` sen `END-DS` e despois `DCL-PROC` | PROVISIONAL; feitos sombra | 10.3 |
| RS-49 | P-spec E con S6 `UNCERTAIN` | S11 e S6b := [] (PROVISIONAL → sombra); S6 non | 10.3 |
| RS-50 | Mesmo fonte con `ASSUMED` e `EVIDENCED` | Mesmos feitos; condición distinta | 10.1 |
| RS-51 | END fixed con MONITOR na cima | `UNCERTAIN` | 9.3 |
| RS-52 | `arr(i)` con DIM declarado despois | Slot USES de `arr` avaliable; atributo `NOT_EVALUABLE_ENTRY` | 11.4, 4.4 |

RS-24 e RS-51 validan a mesma regra desde dous contextos (S11 aniñada e pila simple). Mantéñense os dous.

---

## 15. Decisións

IDs `GF-nn` para trazabilidade. "Orixe" = investigación onde se adoptou ou corrixiu.

| ID | Decisión | Orixe | Estado | Fonte IBM | Casos |
|---|---|---|---|---|---|
| GF-01 | NodeId local; NodeLocator físico | 6.7.1 | ADOPT | — | — |
| GF-02 | NodeCorrespondence e FactCorrespondence con niveis | 6.7.2–6.7.3 | PROVISIONAL | — | — |
| GF-03 | FSK = familia + versión semántica + primarios (D, R); sen posicións, suxeito nin atributos | 6.7.2, 6.7.7, 6.7.9 | ADOPT | — | M-10, M-19 |
| GF-04 | RefExpr de catro compoñentes; resolución como relación separada | 6.7.3 | ADOPT | — | — |
| GF-05 | Agregación de producións (3.3) | 6.7.5, 6.7.7 | ADOPT | — | M-01, M-14, M-21 |
| GF-06 | FactAttributes: estados de entrada e de cobertura; MISSING_ENTRY condicionado | 6.7.7–6.7.8 | ADOPT | — | M-25..M-27 |
| GF-07 | SourcePos/InstancePos; φ_V, ψ funcións condicionadas; ρ relación 1:N | 6.7.9 | ADOPT | — | M-28, M-29, M-33, M-34 |
| GF-08 | H-COORD-1 | 6.6.5 | PV | — | — |
| GF-09 | GOLD-FULL, NRT, GOLD-COND | 6.7.2 | ADOPT | — | — |
| GF-10 | Semántica GN/GU/EXHAUSTIVE; GU como excepción; I1–I9 | 6.7.6–6.7.7 | ADOPT | — | G-01..G-08 |
| GF-11 | Arestas EXACT/LOC/ARG con cont(f) e (D, R) | 6.7.8–6.7.9 | ADOPT | — | M-22..M-24, M-30, M-31 |
| GF-12 | Proposición do bosque de estrelas | 6.7.9 | ADOPT (INF formal) | — | M-11 |
| GF-13 | Emparellamento A (só E/L); ARG diagnóstico | 6.7.9 | ADOPT | — | M-02, M-03 |
| GF-14 | Sinalizadores ortogonais; candidatos con erro fóra do emparellamento; un FP por candidato | v0.1 | ADOPT | — | M-18, M-35 |
| GF-15 | Métricas TP/P/R cons e any; E con todos os candidatos | 6.7.6–6.7.9 | ADOPT | — | M-01, M-15, M-32 |
| GF-16 | Cotas; A-SLOT, C-POT | 6.7.4–6.7.5 | Método ADOPT; hipóteses PROVISIONAL | — | M-04, M-07, M-13 |
| GF-17 | HIT_CLEAN / ATTR_ERROR / ATTR_UNRESOLVED | 6.7.8–6.7.9 | ADOPT | — | M-27 |
| GF-18 | Fichas de familia (13.3) | 6.7.4–6.7.6 | PROVISIONAL (anotación piloto) | — | — |
| GF-19 | OccurrenceSet para CALL_SITE en expresión | v0.1 | PROVISIONAL | — | M-36 |
| GF-20 | Bloqueo en tres familias (LOCK_EXPRESSION, LOCK_RULE, RECORD_LOCK_INTENT) | 6.7.5 | ADOPT | CHAIN CD 7.2 (vixencia INF) | RS-15 |
| GF-21 | CONDITIONED_BY con necesidade/suficiencia; DOU fóra | 6.7.6–6.7.7 | ADOPT | 7.4 CD; CD-R | RS-22, RS-39 |
| GF-22 | Pilas S6 (única, tipada), S6b, S11 separadas | 6.7.7–6.7.8 | ADOPT | 7.4 CD | RS-27..RS-37 |
| GF-23 | Marcaxe de incerteza por espazo sintáctico | 6.7.8 | ADOPT | — | RS-34..RS-36 |
| GF-24 | Opcode descoñecido nunca non estrutural | 6.7.7 | ADOPT | — | RS-27 |
| GF-25 | `SOURCE_VALIDITY` como condición epistémica | 6.7.9, v0.1 | ADOPT | — | RS-50 |
| GF-26 | BEGSR/ENDSR recuperan S11 | 6.7.9 | ADOPT (condicionado) | 7.4 CD | RS-46, RS-47 |
| GF-27 | BEGSR recupera S6b | 6.7.9 | PROVISIONAL (non recupera) | — | RS-34 |
| GF-28 | P B / `DCL-PROC` / P E / `END-PROC` como áncoras | 6.7.9 | PROVISIONAL (sombra) | 7.1 CD (vixencia INF) | RS-48, RS-49 |
| GF-29 | Terminadores como áncoras da súa pila | 6.7.8–6.7.9 | REJECT | — | RS-37 |
| GF-30 | END con MONITOR → `UNCERTAIN` | 6.7.9 | ADOPT (modelo); regra PV | Contradición 7.4 vs RDi 9.6 | RS-24, RS-51 |
| GF-31 | Regras de ámbito local/global e excepcións | 6.7.7 | ADOPT | CD-R 7.4/7.5; verificado 7.1/7.2 | RS-19, RS-33 |
| GF-32 | `order_hypothesis` só metadato; `UNKNOWN(order_rule_pending)` → GU | 6.7.9 | ADOPT | — | RS-41, RS-42, RS-52 |
| GF-33 | Contaminación RESOLUTION/SHAPE/VALUE con `consumes` | 6.7.7–6.7.8 | ADOPT (definición); PROVISIONAL (validación) | — | RS-31..RS-33, RS-43, RS-44 |
| GF-34 | `AMBIGUOUS` con motivo e forma | 6.7.8 | ADOPT | — | RS-45 |
| GF-35 | Resincronización en catro niveis, confirmación por G-BOUND | 6.7.3–6.7.5 | Estrutura ADOPT; suficiencia PROVISIONAL | — | RS-01..RS-23 |
| GF-36 | Contrato IN-EXP | 6.7.3 | ADOPT (contrato); H1–H3 PV | Apéndice E CD 7.2 | M-28 |
| GF-37 | FOR-EACH: recoñecemento incondicional; dispoñibilidade condicionada ao PTF | 6.7.7, v0.1 | ADOPT | What's New in 7.5 (CD); PTF PV | RS-29 |

**Rexeitadas (histórico):**
- atributos secundarios na FSK (6.7.6);
- suxeito na FSK;
- LOC por solapamento (6.7.4);
- emparellamento único con pesos (6.7.5);
- suma de HIT de dúas solucións (6.7.5);
- alternativa B (6.7.9);
- `M_XV⁻¹` como función inversa;
- `INDEPENDENT_ASSUMED` como autorización;
- exclusión da pila de control (6.7.3);
- recuperación por terminador plausible.

---

## 16. Anexo: fontes IBM por release

Só se listan fontes efectivamente consultadas. "Verificado" = consultado na investigación indicada. **CD-R** = referencia achegada pola usuaria sen cotexo propio; o URL concreto non se recolleu no documento (PV).

| Regra | Release | Fonte | Estado |
|---|---|---|---|
| Grupos estruturados: aniñamento completo, non partibles entre detalle/total/subrutina, profundidade 100; DOW cero ou máis; DOU un ou máis; ELSEIF = ELSE + IF; FOR-EACH péchase con ENDFOR | 7.4 | Structured Programming Operations — https://www.ibm.com/docs/sk/ssw_ibm_i_74/rzasd/strupro.htm | CD (6.7.9) |
| END = "fin de calquera operación estruturada" | 7.3 | https://www.ibm.com/support/knowledgecenter/en/ssw_ibm_i_73/rzasd/strupro.htm | CD 7.3; 7.4/7.5 CD-R |
| Lista de END (sen MONITOR) | RDi 9.6 (sen release IBM i) | https://www.ibm.com/support/knowledgecenter/SSAE4W_9.6.0/com.ibm.etools.iseries.ilerpg.ref.doc/topics/zzendyy.htm | CD (sen release) |
| ENDyy cun grupo distinto → erro de compilación | 7.1 | https://www.ibm.com/support/knowledgecenter/en/ssw_ibm_i_71/rzasd/sc092508939.htm | CD 7.1; vixencia INF |
| DOW "mentres a expresión é certa" | 7.3 | https://www.ibm.com/support/knowledgecenter/en/ssw_ibm_i_73/rzasd/zzdow.htm | CD 7.3; 7.4/7.5 CD-R |
| DOWxx: fluxo de probas | 7.3 | https://www.ibm.com/support/knowledgecenter/en/ssw_ibm_i_73/rzasd/zzdowxx.htm | CD 7.3 |
| DOUxx: polo menos unha vez | 7.3 | https://www.ibm.com/support/knowledgecenter/en/ssw_ibm_i_73/rzasd/zzdouxx.htm | CD 7.3; DOU un ou máis en 7.4 CD |
| IFxx e ELSE | 7.1, 7.3 | https://www.ibm.com/support/knowledgecenter/en/ssw_ibm_i_73/rzasd/zzifxx.htm ; https://www.ibm.com/support/knowledgecenter/en/ssw_ibm_i_71/rzasd/sc092508954.htm | CD 7.1/7.3; IF/ELSEIF/ELSE 7.4/7.5 CD-R |
| CASxx sen forma free | 7.1 | https://www.ibm.com/support/knowledgecenter/en/ssw_ibm_i_71/rzasd/sc092508912.htm | CD 7.1; vixencia INF |
| MONITOR e ON-ERROR | 7.1, 7.3 | https://www.ibm.com/support/knowledgecenter/en/ssw_ibm_i_71/rzasd/sc092508966.htm ; https://www.ibm.com/support/knowledgecenter/en/ssw_ibm_i_73/rzasd/yyerror.htm | CD 7.1/7.3 |
| ON-ERROR dentro de MONITOR (Program Exception/Errors) | 7.4 | https://www.ibm.com/docs/en/ssw_ibm_i_74/rzasd/progxpe.htm | CD |
| FOR-EACH base en 7.5; 7.3/7.4 con PTF de compilación (2.ª metade 2020) | 7.5 | What's New in 7.5 — https://www.ibm.com/docs/en/ssw_ibm_i_75/rzasd/rpgrelv7r5.htm | CD; número de PTF PV |
| WHEN-IN/WHEN-IS; ENUM | Posterior a 7.5 | What's New since 7.5 — https://ibm.com/docs/en/ssw_ibm_i_75/rzasl/rpgrelv7r5post.htm | CD; 7.4 PV |
| Directivas: columnas, contextos, `/FREE` ignorado, barra + nome, `/SET`, `/RESTORE`, `/OVERLOAD` | 7.4 | https://www.ibm.com/docs/ssw_ibm_i_74/rzasd/compdir.htm | CD |
| Fully free-form; `/FREE` non permitido en `**FREE`; modo das copias | 7.4 | https://www.ibm.com/support/knowledgecenter/ssw_ibm_i_74/rzasd/ssfree.htm | CD |
| Common Entries | 7.3 | https://www.ibm.com/support/knowledgecenter/en/ssw_ibm_i_73/rzasd/coment.htm | CD 7.3; 7.4 CD-R |
| `**FREE`/`**END-FREE` para preprocesadores | 7.2 | Programmer's Guide, Appendix E — https://www.ibm.com/support/knowledgecenter/ssw_ibm_i_72/rzasc/preproc.htm | CD 7.2; vixencia INF |
| Cycle vs Linear (inicialización e peche) | 7.4 | https://ibm.com/support/knowledgecenter/ssw_ibm_i_74/rzasd/cycvslinear.htm | CD |
| Ciclo detallado | 7.4 | https://www.ibm.com/support/knowledgecenter/ssw_ibm_i_74/rzasd/pgmcycobj.htm | CD |
| Ámbito local/global; subrutinas e etiquetas; campos de E/S | 7.2 | https://www.ibm.com/support/knowledgecenter/ssw_ibm_i_72/rzasd/hsbscp.htm | CD 7.2; 7.4/7.5 CD-R |
| KLIST/PLIST globais e locais | 7.1 | https://www.ibm.com/support/knowledgecenter/en/ssw_ibm_i_71/rzasd/sc09250870.htm | CD 7.1; 7.4/7.5 CD-R |
| Orde do subprocedemento | 7.1 | https://www.ibm.com/support/knowledgecenter/en/ssw_ibm_i_71/rzasd/sc09250867.htm | CD 7.1; vixencia INF |
| Almacenamento estático e LR | 7.1 | https://www.ibm.com/support/knowledgecenter/en/ssw_ibm_i_71/rzasd/sc092508174.htm | CD 7.1 |
| CHAIN | 7.2 | https://www.ibm.com/support/knowledgecenter/ssw_ibm_i_72/rzasd/zzchain.htm | CD 7.2; vixencia INF |
| SQL embebido en RPG (delimitadores, continuación, comentarios, INCLUDE) | 7.2 | rzajpembedirpg.htm, rzajpcontinuationirpg.htm, rzajpcommentsirpg.htm, rzajpincludecodeirpg.htm (ssw_ibm_i_72/rzajp) | CD 7.2; fóra do MVP |
| Embedded SQL programming (inclúe "Using directives in ILE RPG applications that use SQL") | 7.4 | https://www.ibm.com/docs/ssw_ibm_i_74/rzajp/rzajppdf.pdf?lang=en | Existencia CD; contido CD-R |

---

## 17. Anexo: limitacións e traballo pendente

### 17.1 PV restantes

| ID | Descrición | Tipo | Impacto | Condición de peche | Bloquea |
|---|---|---|---|---|---|
| PV-01 P-LAB-ORDER | Efecto da orde das declaracións por clase (LIKE, LIKEDS, LIKEREC, EXTNAME, referencias simples, DIM/LEN con constante; cualificadas ou non; DS QUALIFIED ou non; fixed/free) | Laboratorio 7.4 e 7.5 por separado | Resolucións con declaración posterior (GU mentres tanto) | Compilar a matriz; RNF, listing e obxecto por variante | Validación |
| PV-02 P-LAB-END | END con MONITOR; END con FOR-EACH | Laboratorio ou documentación por release | S11 en fixed | Listing e erros de compilación en 7.4 e 7.5 | Validación |
| PV-03 P-LAB-NEST | Subrutinas aniñadas | Documentación ou laboratorio | Áncora S6b | Regra explícita ou erro de compilación | Validación |
| PV-04 | Bloques declarativos free sen pechar antes de `DCL-PROC` | Documentación ou laboratorio | Áncora S6 en free | Ídem | Validación |
| PV-05 | Vixencia en 7.4/7.5 da orde do subprocedemento | Documental | Áncoras P B / P E | Páxina 7.4/7.5 | Validación |
| PV-06 | Terminación implícita de DS en fixed | Documental | S6 e G-BOUND de D-specs fixed | Regra IBM 7.4/7.5 | Implementación de G-BOUND fixed |
| PV-07 | Táboa de opcodes con celas PV | Documental | SETS_INDICATOR, IO_OPERATION, LOCK_RULE | Táboa 7.4/7.5 opcode a opcode | Implementación desas familias |
| PV-08 | PTF de FOR-EACH en 7.4 | Documental | Perfil de capacidades | Número de PTF | Non |
| PV-09 | WHEN-IN/WHEN-IS e ENUM en 7.4 | Documental | S11, S6 | What's New since 7.4 | Non |
| PV-10 | Cotexo propio das referencias CD-R (IF, ELSEIF, ELSE, DOW, ámbito e END 7.4/7.5) e rexistro dos seus URL | Documental | Trazabilidade | Rexistrar URL e texto | Non |
| PV-11 | H-COORD-1 e B↔K en DBCS | Laboratorio | Coordenadas | Listing como oráculo | Validación |
| PV-12 | Equivalencia de IN-EXP (H1); aceptación de `**END-FREE` (H2); efecto do branqueo (H3) | Laboratorio / H1 do arnés | IN-EXP | Listing *SHOWCPY; probas por candidato | Validación |
| PV-13 | Comportamentos do compilador: directivas descoñecidas, directivas na sección de datos, `/FREE` en fully free | Laboratorio | Diagnósticos L4 | Listing | Non |
| PV-14 | Anotación piloto e acordo por ficha | Empírico | Fichas (GF-18) | 5–8 unidades, dúas anotadoras | Estabilidade do documento |
| PV-15 | A-SLOT e C-POT | Empírico | Só cotas | Adxudicacións reais | Non |
| PV-16 | Suficiencia do vector de estado (RS-01..RS-52) | Execución do arnés | Resincronización | Ningún caso con diverxencia non detectada | Validación |

### 17.2 Control de calidade da v0.1

| Comprobación | Resultado |
|---|---|
| Definicións contraditorias entre seccións | Revisadas. Diferenza deliberada coa 6.7.9 resolta en 7.4 (sinalizadores ortogonais en lugar de precedencia exclusiva, GF-14) |
| Termos definidos | Secc. 2.1, 4, 5 e 6 |
| PV/PROVISIONAL descritos como ADOPT | Non: as áncoras PROVISIONAL producen sombra (10.4); ordes e END con MONITOR non autorizan afirmacións |
| Candidatos problemáticos excluídos do denominador | Non: E inclúe conflitos, erros de fronteira, violacións e U (7.5) |
| Ausencia de evidencia vs evidencia negativa | Secc. 3.4 e estados de cobertura (4.4) |
| Versión, PTF, CCSID e contexto | Secc. 5.1, 9.2, 16 e 17.1 |

### 17.3 Decisións que requiren revisión antes dunha especificación estable

1. GF-14 (sinalizadores ortogonais): novo na v0.1; revisar co caso M-35.
2. GF-19 (OccurrenceSet de CALL_SITE): novo na v0.1; validar coa anotación piloto.
3. GF-18 (fichas): dependen da anotación piloto.
4. GF-27 e GF-28 (áncoras provisionais): dependen de PV-03..PV-05.
5. GF-30 (END con MONITOR): depende de PV-02.
6. GF-32 e GF-33 (orde e contaminación): dependen de PV-01.
7. GF-35 (suficiencia da resincronización): depende de PV-16.
8. Cotexo das referencias CD-R (PV-10).
