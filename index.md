---
title: "SAV: Informace pro studenty"
lang: cs
---

# [Statická analýza a verifikace](https://www.fit.vut.cz/study/course/SAV)
{: .no_toc }

zimní semestr 2026/2027
{: .page-subtitle }

<div id="page-toc" markdown="block">
- TOC
{:toc}
</div>

---

(původní stránka byla převzata po T. Vojnarovi)

## Informace, termíny

*Zde se objevují upozornění na nové závažné informace, blížící se termíny apod.*

* **Stream/záznam z přednášek** je k dispozici na [YouTube](https://www.youtube.com/playlist?list=PLQ5zh2YCTsUY).

---

## Přednášky

* [Úvod, základní pojmy](2026/sav26-intro.pdf)
  ([handout](2026/sav26-intro-handout.pdf))
* [Temporální logiky CTL*, CTL, LTL (a lehký úvod do explicitního CTL model checkingu)](2026/sav26-temp-logics.pdf)
  ([handout](2026/sav26-temp-logics-handout.pdf))
* [LTL model checking, Büchiho automaty](2026/sav26-buchi-ltl-mc.pdf)
  ([handout](2026/sav26-buchi-ltl-mc-handout.pdf))
* [Binární rozhodovací diagramy](2026/sav26-bdds.pdf)
  ([handout](2026/sav26-bdds-handout.pdf))
* [Řešení SAT a SMT problémů](2026/sav26-sat-smt.pdf)
  ([handout](2026/sav26-sat-smt-handout.pdf))
* [Svazy](2026/sav26-lattices.pdf)
  ([handout](2026/sav26-lattices-handout.pdf))
* [Predikátová abstrakce](2026/sav26-predicate-abstraction.pdf)
  ([handout](2026/sav26-predicate-abstraction-handout.pdf))
* [Symbolická exekuce](2026/sav26-symbolic-execution.pdf)
  ([handout](2026/sav26-symbolic-execution-handout.pdf))
* [Abstraktní interpretace](2026/sav26-abstract-interpretation.pdf)
  ([handout](2026/sav26-abstract-interpretation-handout.pdf))
* [Deduktivní verifikace](2026/sav26-deductive-verification.pdf)
  ([handout](2026/sav26-deductive-verification-handout.pdf))
* [Analýza toku dat, ukazatelové analýzy](2026/sav26-dataflow-analysis.pdf)
  ([handout](2026/sav26-dataflow-analysis-handout.pdf))

<!-- další přednášky budou průběžně doplňovány -->

<!--
*  + [příklad na procvičení predikátové abstrakce](OLD-2025/Lectures/2025/SAV-priklad-predikatova-abstrakce.pdf)
 [redukovaný produkt (F. Nečas)](OLD-2025/Lectures/2025/reduced-product.pdf) + [příklad na procvičení abstraktní interpretace](OLD-2025/Lectures/2025/SAV-priklad-abstraktni-interpretace.pdf)
-->

### Demonstrační příklady -- mimo již výše uvedené

* v případě potřeby bude průběžně doplňováno
<!-- - [Predikátová abstrakce, LTL a Büchiho automaty, BDDs, abstraktní interpretace, analýza toku dat](OLD-2025/Lectures/2025/SAV-procviceni-PA-BA-BDD-AI-DFA.pdf) -->

---

## Projekt

Informace o projektu budou k dispozici.

* **Cílem projektu** je bližší seznámení se s vybraným nástrojem pro statickou analýzu a/nebo verifikaci a principy, na nichž je založen, reprodukce dostupných případových studií pro zvolený nástroj (ideálně s nějakými modifikacemi, aby se ověřilo, jak moc je nástroj vyladěn jen pro dané úlohy), vlastní experimenty s uvedeným nástrojem. Výjimečně lze akceptovat i nástroj pro dynamickou analýzu, který je založen na netriviálních formálních kořenech. Lze také experimentovat s "podpůrnými" nástroji např. pro SAT/SMT solving, práci s BDD, automaty, apod.

* Projekt je za **30 bodů** celkem. Výsledky projektů se odevzdávají formou technické zprávy, která bude mít tři hlavní části:

  1. **Popis nástroje**, přičemž důraz je na **matematické/algoritmické/věcné principy**, na kterých nástroj stojí. Použití nástroje z uživatelského pohledu je možno uvést, ale v míře spíše menší, ideálně jako odrazový můstek pro popis principů.
  2. **Popis reprodukovaných experimentů**: jaké experimenty byly reprodukovány, s jakými výsledky, k jakým pokusům o modifikace došlo, jak dopadly. (Pokud žádné stávající experimenty nejsou dostupné, je možno je nahradit větším důrazem na níže uvedený bod.)
  3. **Popis vlastních originálních experimentů**: ideálně nad školními projekty, volně dostupným software apod. (Uměle vytvořené příklady jsou možné, ale ne úplně ideální, pokud neukazují něco zcela zásadního. Pouhá modifikace parametrů či dílčích částí stávajících experimentů spadá do výše uvedeného bodu.)

  Každá část cca 3–5 stran v podobném formátu jako diplomová práce, každá za 10 bodů, hodnoceno dle míry zpracování a originality. Při přípravě lze užít libovolné LLM, **ALE** je na Vás, abyste AI uřídili tak, že mi poskytne stručné, relevantní a pravdivé informace, které mi umožní se rychle zorientovat (za předpokladu nulové znalosti daného nástroje a jeho principů). Jinými slovy: nechci číst žádnou reklamu, nechci číst nic zbytečného, žádný AI slop, ale také chci vše dostatečně a rychle pochopit.

* Do **22. 11. 2026 je nutno registrovat nástroje**, na které se jednotliví studenti zaměří (jde zejména o kontrolu toho, zda se projekt zaměřený na daný nástroj dá rozumně řešit---pokud si vyberete triviální nástroj, budete zřejmě mít problémy o něm něco zajímavého sepsat). Registraci proveďte [zasláním e-mailu O. Lengálovi](mailto:lengal@fit.vutbr.cz?subject=%5BSAV-26%5D%20Registrace%20projektu).

* Projekt bude obhajován formou **prezentace** ve dvou možných termínech (bez omezení kapacity), které **BUDOU UPŘESNĚNY**.  Plán je mít jeden před prvním termínem zkoušky a druhý na konci zkouškového.  Podotýkám, že v předmětu je nutný zápočet z projektu, takže při volbě druhého termínu hrozí nebezpečí, že i s úspěšně zvládnutou zkouškou při nedostatečně zpracovaném projektu předmětem neprojdete.

* Termín odevzdání vypracované technické zprávy v pdf přes IS VUT/Moodle **BUDE UPŘESNĚN** (počítejte zhruba týden před prezentací).  <!-- **19. 12. 2025 12:00 CET**. -->

* Průběžně doplňovaný seznam zaregistrovaných studentů pro řešení projektu je uveden [ZDE](https://www.fit.vut.cz/study/course/SAV/private/Projekt-SAV-2026.txt).

* **Prémiové body** (až 10 za vynikající výkon): Analýza zaměřená na kód Linuxového jádra (či jiného otevřeného OS) či některého reálného open source software, zejména v případě nalezení reálných nareportovaných chyb.  Možnost kombinace s AI.

* **Odevzdání projektu:** přes elearning (Moodle) VUT. Odevzdat je nutno pdf soubor technické zprávy a volitelně archív s provedenými experimenty a jejich výsledky.

---

## Monografie, přehledové články

### Doporučený základ

- B. Křena, T. Vojnar. [Automated Formal Analysis and Verification: An Overview](https://www.fit.vut.cz/person/vojnar/public/Publications/ijgs-13.pdf). International Journal of General Systems, 42(4):335-365, Taylor and Francis, 2013. -- *stručný přehled celé oblasti, volně dostupný -- dobrý první text*
- A. Møller, M.I. Schwartzbach. [Static Program Analysis](https://cs.au.dk/~amoeller/spa/). Aarhus University, 2026. -- *volně dostupné skriptum: analýza toku dat, ukazatelové analýzy*
- C. Baier, J.-P. Katoen. [Principles of Model Checking](https://mitpress.mit.edu/books/principles-model-checking). MIT Press, 2008. -- *standardní učebnice model checkingu: CTL/LTL, Büchiho automaty*
- X. Rival, K. Yi. [Introduction to Static Analysis: An Abstract Interpretation Perspective](https://mitpress.mit.edu/books/introduction-static-analysis). MIT Press, 2020. -- *abstraktní interpretace od základů*
- A.R. Bradley, Z. Manna. [The Calculus of Computation: Decision Procedures with Applications to Verification](https://link.springer.com/computer/theoretical+computer+science/book/978-3-540-74112-1). Springer, 2007. -- *deduktivní verifikace, Hoareova logika, rozhodovací procedury*
- D. Kroening, O. Strichman. [Decision Procedures: An Algorithmic Point of View](https://www.decision-procedures.org/). Springer, 2016. -- *SAT a SMT solving algoritmicky*

<details markdown="block">
  <summary>Další literatura (13 titulů)</summary>

- E.M. Clarke, T.A. Henzinger, H. Veith, R. Bloem (Eds.). [Handbook of Model Checking](https://link.springer.com/book/9783319105741). Springer, 2018.
- E.M. Clarke, O. Grumberg, D. Kroening, D. Peled, H. Veith. [Model Checking](https://mitpress.mit.edu/books/model-checking-second-edition), 2nd edition. MIT Press, 2018.
- G.J. Holzmann. [The SPIN Model Checker: Primer and Reference Manual](https://dl.acm.org/doi/10.5555/1405716). Addison-Wesley Professional, 2003.
- M. Ben-Ari. [Principles of the Spin Model Checker](https://dl.acm.org/doi/10.5555/1349767). Springer, 2008.
- A. Valmari. [The State Explosion Problem](https://link.springer.com/chapter/10.1007/3-540-65306-6_21). Lectures on Petri Nets I: Basic Models, Lecture Notes in Computer Science 1491, Springer-Verlag 1998, pp. 429-528. (starší, ale stále zajímavé)

- F. Nielson, H.R. Nielson, C. Hankin. [Principles of Program Analysis](https://link.springer.com/book/9783540654100). Springer-Verlag, 2005.
- U. Khedker, A. Sanyal, B. Sathe. [Data Flow Analysis: Theory and Practice](https://www.cse.iitb.ac.in/~uday/dfaBook-web/). CRC Press, 2009. Na stránce jsou k dispozici také odpovídající slajdy.
- A.V. Aho, M.S. Lam, R. Sethi, J.D. Ullman. [Compilers: Principles, Techniques, and Tools](http://dragonbook.stanford.edu/). Addison Wesley, 2nd ed., 2006. Část věnovaná statické analýze.
- B. Chess, J. West. [Secure Programming with Static Analysis](https://dl.acm.org/doi/10.5555/1406221). Addison-Wesley Professional, 2007.

- A. Biere, M. Heule, H. Van Maaren, T. Walsh (Eds.). [Handbook of Satisfiability](https://www.iospress.com/catalog/books/handbook-of-satisfiability-2), 2nd edition. IOS Press, 2021.

- Y. Bertot, P. Castéran. [Interactive Theorem Proving and Program Development: Coq'Art: The Calculus of Inductive Constructions](https://www.labri.fr/perso/casteran/CoqArt/index.html). Springer, 2010.
- B.C. Pierce. [Types and Programming Languages](https://www.cis.upenn.edu/~bcpierce/tapl/). MIT Press, 2002.
- B.C. Pierce (Ed.). [Advanced Topics in Types and Programming Languages](https://www.cis.upenn.edu/~bcpierce/attapl/). MIT Press, 2004.

</details>

---

## Nástroje

*Upozornění: (1) Níže jsou uvedeny jen některé příklady existujících nástrojů, v žádném případě se nejedná o úplný seznam! (2) Uvedené krátké charakteristiky nebyly vždy získány na základě vlastní zkušenosti s příslušným nástrojem a nemusí být přesné -- naleznete-li nějakou nepřesnost či rozpor, prosím napište mi.*

Zajímavý "experience report": M. Dodds. [What Works (and Doesn't) Selling Formal Methods](https://www.galois.com/articles/what-works-and-doesnt-selling-formal-methods)

[Competition on Software Verification (SV-COMP)](https://sv-comp.sosy-lab.org/) -- mezinárodní soutěž ve verifikaci SW

### Model checking

- [Spin](https://spinroot.com/spin/whatispin.html) -- verifikace (nejen) distribuovaných SW systémů, vstupem je specializovaný modelovací jazyk Promela (existují překladače do Promely z některých dalších jazyků)

- [CPAchecker](https://cpachecker.sosy-lab.org/) -- konfigurovatelný nástroj pro verifikaci software, zahrnuje model checking založený na predikátové abstrakci a interpolaci
- [CBMC](https://www.cprover.org/cbmc/) -- omezený model checking C programů
- [ESBMC](https://github.com/esbmc/esbmc) -- omezený model checking C programů
- [Smack](https://smackers.github.io/) -- omezený model checking C programů v kombinaci s řadou dalších analýz
- Blast -- verifikace C programů (již starší nástroj), základem je predikátová abstrakce a interpolace, nová verze je dostupná [zde](https://forge.ispras.ru/projects/blast/) v rámci projektu Linux Driver Verification
- [Divine](https://divine.fi.muni.cz/) -- model checking v paralelním a distribuovaném prostředí s využitím řady vstupních formátů (včetně C/C++)
- [2LS](https://github.com/diffblue/2ls) -- open source analyzátor spojující principy omezeného model checkingu, k-indukce a abstraktní interpretace **FIT VUT**{: .label .label-fit }
- [Diffblue](https://www.diffblue.com/) -- firma stojící za komercionalizací a dalším rozvojem např. CBMC či 2LS
- [Ultimate Automizer](https://www.ultimate-pa.org/) -- C model checker využívající predikátové abstrakce a teorie automatů

- [Java PathFinder -- JPF](https://github.com/javapathfinder) -- verifikace a testování Java programů (viz i dále zmíněné nástroje s ním spojené)
- [JBMC](https://www.cprover.org/jbmc/) -- omezený model checking Java programů
- [Lincheck](https://github.com/JetBrains/lincheck) -- omezený model checking a stress testing paralelních Java/Scala/Kotlin programů

- [Kani](https://github.com/model-checking/kani) -- omezený model checking Rust programů (AWS)

- [JKind](https://loonwerks.com/tools/jkind.html) -- nekonečně stavový model checking synchronních systémů popsaných v jazyce Lustre

- [NuSMV a NuXMV](https://nusmv.fbk.eu/) -- symbolický model checking (nejen) HW
- [ABC](http://www.eecs.berkeley.edu/~alanmi/abc/) -- systém pro syntézu a verifikaci HW (zahrnuje omezený model checking, včetně různých pokročilých technik vycházejících ze základních myšlenek BMC)
- [Cadence Verification](http://www.cadence.com/products/fv/pages/default.aspx) -- komerční nástroj pro verifikaci hardware od Cadence
- [Questa Formal Verification Apps](https://www.siemens.com/en-us/products/ic/questa-one/formal-verification/) -- verifikace HW, Siemens EDA
- [Static and Formal Verification at Synopsys](https://www.synopsys.com/verification/static-and-formal-verification.html) -- verifikace HW, Synopsys
- [Oski/NVIDIA](https://blogs.nvidia.com/blog/oski-formal-verification/) -- společnost neprodukovala přímo nástroj, ale nabízela verifikaci s využitím model checkingu
- [EBMC](https://www.cprover.org/ebmc/web/) -- omezený model checking pro Verilog (vychází ze CBMC)

- [Uppaal](https://uppaal.com/) -- model checking RT systémů popsaných časovanými automaty

- [Prism](https://www.prismmodelchecker.org/) -- pravděpodobnostní model checker nad Markovskými systémy
- [Storm](https://www.stormchecker.org/) -- pravděpodobnostní model checker nad Markovskými systémy, syntéza pravděpodobnostních systémů **FIT VUT (spolupráce)**{: .label .label-fit }

- [ProB](https://prob.hhu.de/w/index.php?title=Main_Page) -- model checker podporující metodu B pro vývoj vestavěných kritických systémů (aplikace např. v oblasti vlaků, metra apod.: Alstom, ClearSy, Siemens, Thales)

- [TTool](https://ttool.telecom-paris.fr/) -- simulační i formální verifikace spolehlivosti (safety), bezpečnosti (security) i výkonnosti vestavěných systémů modelovaných pomocí SysML/UML s využitím model checkingu i automatizovaného dokazování teorémů (security, kryptografie)

- [nidhugg](https://github.com/nidhugg/nidhugg) -- stateless model checking pro paralelní programy se slabými paměťovými modely
- [Concuerror](https://concuerror.com) -- stateless model checking pro paralelní programy v jazyce Erlang

- [TLA+](https://lamport.azurewebsites.net/tla/tla.html) -- jazyk pro modelování systémů a protokolů a prostředí s model checkerem pro jejich verifikaci
- [Apalache](https://github.com/apalache-mc/apalache) -- symbolický model checking TLA+ vysoko-úrovňových specifikací systémů ([Informal Systems](https://github.com/informalsystems))

- ...

### Statická analýza, analýza toku dat, abstraktní interpretace, symbolická exekuce, ...

- [Přehled nástrojů pro statickou/dynamickou analýzu C kódu](https://www.spinroot.com/static/)
- [Seznam nástrojů pro statickou analýzu na Wikipedii](https://en.wikipedia.org/wiki/List_of_tools_for_static_code_analysis)
- [Zajímavé srovnání některých nástrojů pro statickou analýzu](http://delab.csd.auth.gr/~katsaros/STPSA_2011.pdf)

- [Black Duck](https://www.blackduck.com/) -- komerční nástroje pro statickou analýzu C/C++/Java (chybové vzory, analýza toku dat, vylučování nereálných chyb), dříve Coverity, pak Synopsys
- [Klocwork](https://www.perforce.com/products/klocwork) (Perforce) -- komerční nástroje pro statickou analýzu C/C++/Java/C# (chybové vzory, analýza toku dat, vylučování nereálných chyb)
- [CodeSonar](https://www.adacore.com/codesecure) (AdaCore) -- komerční nástroje pro statickou analýzu C/C++ (chybové vzory, analýza toku dat, vylučování nereálných chyb)
- [Microsoft Code analysis for C/C++](https://learn.microsoft.com/en-us/cpp/code-quality/code-analysis-for-c-cpp-overview?view=msvc-170&viewFallbackFrom=vs-2017) -- statická analýza vestavěná do VisualStudia, (zřejmě) chybové vzory a symbolická exekuce založená na využití SMT (Z3), možnost anotací
- Parfait -- interní nástroj v rámci Oracle, analýza toku dat, chybové vzory, ...
- [Frama-C](https://frama-c.com/) -- nástroj zahrnující abstraktní interpretaci pro C i deduktivní verifikaci C kódu anotovaného ACSL od francouzské agentury pro atomovou energii (CEA)
- [Facebook/Meta Infer](https://fbinfer.com/) -- komerční (ale open source) nástroj založený na abstraktní interpretaci zaměřený na vybrané typy chyb
- [Pluginy pro Facebook Infer a Frama-C](https://www.fit.vut.cz/research/group/verifit/public/tools/sa-plugins/) **FIT VUT**{: .label .label-fit }
- [MOPSA analyzer](https://gitlab.com/mopsa/mopsa-analyzer) -- akademický framework pro tvorbu statických analyzátorů, hodně modulární, postavený na abstraktní interpretaci a napsaný v OCamlu (verze v prohlížeči: [link](https://try-mopsa.rmonat.fr/))
- [Facebook SPARTA](https://engineering.fb.com/2019/02/20/open-source/sparta/) -- komerční (ale open source) prostředí pro tvorbu abstraktních interpretací používané např. v optimalizátoru ReDex pro Android
- [PhASAR](https://phasar.org) -- prostředí pro tvorbu inter-procedurálních statických analýz nad C/C++ s důrazem na analýzu toku dat
- [SeaHorn](https://seahorn.github.io/) -- framework pro analýzu programů postavený nad LLVM využívající překladu programů do Hornových klauzulí a jejich následné řešení

- [Coderrect Scanner](https://coderrect.com) -- statická analýza (ukazatelová analýza, analýza toku dat) specializovaná pro detekci chyb typu "data race"

- [Slam](https://www.microsoft.com/en-us/research/project/slam/) a [Static Driver Verifier](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/static-driver-verifier) -- verifikace driverů v MS Windows, dříve s využitím predikátové abstrakce, nyní s využitím symbolické exekuce založené na SMT
- [KLEE](https://klee.llvm.org/) -- kombinace statické analýzy založené na symbolickém provádění a testování
- [Symbiotic](https://github.com/staticafi/symbiotic) -- kombinuje instrumentaci kódu o monitory sledující verifikované vlastnosti, slicing a symbolickou exekuci (existuje i kombinace s nástrojem [Predator](https://www.fit.vut.cz/research/group/verifit/public/tools/predator/))
- [SymbolicPathFinder (SPF)](https://github.com/SymbolicPathFinder/jpf-symbc) -- rozšíření výše uvedeného nástroje JPF pro symbolickou exekuci Java programů
- [Java Ranger](https://github.com/vaibhavbsharma/java-ranger) -- úprava výše uvedeného nástroje SPF s podporou slučování symbolických cest
- [JDart](https://github.com/tudo-aqua/jdart) -- úprava výše uvedeného nástroje JPF pro konkolické provádění
- [Gillian](https://gillianplatform.github.io) -- separační logika, symbolické provádění pro JavaScript a C
- [CrossHair](https://github.com/pschanely/CrossHair) -- statická i dynamická analýza pro Python, symbolická a konkolická exekuce, fuzzing, ...

- [Certora Prover](https://www.certora.com/prover) -- symbolická exekuce pro formální verifikaci smart kontraktů (Certora). K dispozici také další nástroje: fuzz testing.

- [FindBugs](https://findbugs.sourceforge.net/) -- volně dostupný nástroj pro statickou analýzu Javy (chybové vzory, analýza toku dat)
- [SpotBugs](https://spotbugs.github.io/) -- nástupce FindBugs
- [Clang Static Analyzer](https://clang-analyzer.llvm.org/) -- statický analyzátor pro C a Objective C, využívá chybové vzory, analýzu toku dat
- [Statická analýza v GCC](https://gcc.gnu.org/wiki/StaticAnalyzer) -- statická analýza založená na chybových vzorech (např. double-free, use-after-free) v rámci gcc
- [SonarQube](https://www.sonarsource.com/products/sonarqube/) -- analýza toku dat a chybové vzory pro vybrané chyby v kódu i zranitelnosti z hlediska bezpečnosti nad řadou různých jazyků
- [Cppcheck](https://cppcheck.sourceforge.io/) -- statický analyzátor pro C/C++, relativně jednoduché vyhledávání chybových vzorů v toku řízení
- [cppclean](https://github.com/myint/cppclean) -- statická analýza programu v C++, vyhledávání chybových vzorů nad AST
- [Sparse](https://en.wikipedia.org/wiki/Sparse) -- statická analýza pro jádro Linuxu

- [PHPStan](https://phpstan.org) -- statická analýza php

- [Cobra](https://space-ros.github.io/docs/rolling/Related-Projects/Cobra.html) -- interaktivní lightweight statická analýza zaměřená na vyhledávání chybových vzorů ve velmi velkých programech (od G. Holzmanna, autora Spinu, použito mj. v NASA)
- [OpenScanHub](https://openscanhub.dev) -- lightweight statická analýza i dynamická analýza, obaluje řadu nástrojů jako cppcheck a zpřístupňuje je přátelsky vývojářům (použito mj. při vývoji RHEL)
- [DiffKemp](https://github.com/diffkemp/diffkemp) -- využití statické analýzy pro ověřování, zda při refaktoringu nedochází k nežádoucím změnám sémantiky, aplikováno např. na jádro RHEL či GNU Linux (spolupráce s **Red Hat**) **FIT VUT (spolupráce)**{: .label .label-fit }

- [AbsInt](https://www.absint.com/) a [Astrée](https://www.astree.ens.fr/) -- komerční nástroje pro statickou analýzu (abstraktní interpretaci) vestavěných systémů, zejména analýzu časování, práce se zásobníkem a ověřování absence runtime chyb (spolehlivá)
- [PolySpace](http://www.mathworks.com/products/polyspace/?s_cid=wiki_polyspace_2) -- komerční nástroje pro statickou analýzu vestavěných systémů reálného času v C, C++, Adě (abstraktní interpretace)

- [Daisy](https://github.com/malyzajko/daisy) -- analýza toku dat a analýza založená na optimalizačních problémech pro analýzu a optimalizaci numerických programů

- [TAJS](https://www.brics.dk/TAJS/) -- statická analýza pro JavaScript

- [gdfa: A Generic Data Flow Analyzer for GCC](https://www.cse.iitb.ac.in/grc/index.php?page=gdfa) -- jednoduché generické prostředí pro tvorbu analýz toku dat (demonstrující principy z knihy Uday P. Khedker, Amitabha Sanyal, Bageshri Karkare: Data Flow Analysis: Theory and Practice)

- [Predator](https://www.fit.vut.cz/research/group/verifit/public/tools/predator/) -- nástroj pro verifikaci C programů zaměřený na manipulaci s dynamickými datovými strukturami (využívá grafy, v principu založen na separační logice) **FIT VUT**{: .label .label-fit }
- [Forester](https://www.fit.vut.cz/research/group/verifit/public/tools/forester/) -- starší, již nevyvíjený nástroj pro verifikaci C programů zaměřený na manipulaci s dynamickými datovými strukturami (založen na stromových automatech) **FIT VUT**{: .label .label-fit }

- AProVE -- kombinace abstraktní interpretace pro ověření korektnosti práce s pamětí a vystavění abstraktního modelu, následovaná různými technikami pro dokazování konečnosti/složitosti běhu (s využitím SMT)

- [Loopus](https://forsyte.at/software/) -- statická analýza zaměřená na automatickou analýzu složitosti u celočíselných programů v C (viz i jeho reinkarnace v rámci prostředí Infer -- pluginy pro Infer z **FIT VUT**)

- ...

### Theorem proving, SAT solving, SMT solving, rozhodovací procedury

- [PVS](https://pvs.csl.sri.com/) -- interaktivní theorem prover
- [Rocq](https://rocq-prover.org/) (dříve Coq) -- interaktivní theorem prover
- [HOL](https://www.cl.cam.ac.uk/research/hvg/HOL/) -- interaktivní theorem prover
- [ACL2](https://www.cs.utexas.edu/~moore/acl2/) -- interaktivní theorem prover
- [Lean](https://leanprover.github.io/) -- interaktivní theorem prover

- [Vampire](https://vprover.github.io) -- plně automatický theorem prover pro predikátovou logiku s řadou dalších zajímavých funkcionalit (výpočet interpolantů apod.)

- [SAT Competition](https://satcompetition.github.io/) -- soutěž o nejlepší nástroj pro řešení SAT problému
- [MapleSAT](https://maplesat.github.io/solvers.html)
- [Kissat SAT Solver](https://fmv.jku.at/kissat/)
- [CaDiCaL](https://fmv.jku.at/cadical/)

- [SMT-Comp](https://smt-comp.github.io/) -- soutěž o nejlepší nástroj pro řešení problémů SMT (SAT modulo teorie)
- [Z3](https://github.com/Z3Prover/z3)
- [MathSAT](https://mathsat.fbk.eu/)
- [CVC5](https://cvc5.github.io/)
- [Yices2](https://yices.csl.sri.com/)
- [Boolector](https://fmv.jku.at/boolector/)
- [SMTInterpol](https://ultimate.informatik.uni-freiburg.de/smtinterpol/)
- [what4](https://www.galois.com/articles/what4-new-library-to-help-devs-build-verification-program-tools) -- knihovna pro tvorbu analyzátorů nad SMT
- [Amaya](https://github.com/MichalHe/amaya) -- nástroj pro rozhodování splnitelnosti formulí lineární celočíselné aritmetiky **FIT VUT**{: .label .label-fit }

- [Z3str3RE](https://z3string.github.io/z3str3RE/readme.html) a [Z3str4](https://z3str4.github.io/) -- nástroje pro ověřování splnitelnosti formulí nad řetězci postavené nad SMT solverem Z3
- [Z3-Noodler](https://github.com/VeriFIT/Z3-Noodler) -- nástroj pro ověřování splnitelnosti formulí nad řetězci **FIT VUT**{: .label .label-fit }
- [Retro](https://github.com/VeriFIT/retro) -- nástroj pro ověřování splnitelnosti formulí nad řetězci **FIT VUT**{: .label .label-fit }
- [Z3-Trau](https://github.com/diepbp/z3-trau) -- nástroj pro ověřování splnitelnosti formulí nad řetězci **FIT VUT (spolupráce)**{: .label .label-fit }
- [Sloth](https://github.com/uuverifiers/sloth) -- nástroj pro ověřování splnitelnosti formulí nad řetězci **FIT VUT (spolupráce)**{: .label .label-fit }
- [Ostrich](https://github.com/uuverifiers/ostrich) -- nástroj pro ověřování splnitelnosti formulí nad řetězci

- [MONA](https://github.com/cs-au-dk/MONA) -- nástroj pro ověřování platnosti formulí logik WS1S a WS2S (jde o slabé monadické logiky druhého řádu, používáné často pro usuzování např. o stromových datových strukturách)

- [SL-COMP](https://sl-comp.github.io) -- soutěž o nejlepší nástroj pro splnitelnost/inkluze formulí separační logiky (vhodná pro popis konfigurací programů s ukazateli a dynamickými datovými strukturami)
- [Astral](https://github.com/TDacik/Astral) -- nástroj pro rozhodování silně-separační logiky **FIT VUT**{: .label .label-fit }
- [Facebook/Meta Infer Biabduction](https://fbinfer.com/docs/1.1.0/checker-biabduction/) -- nástroj založený na separační logice a tzv. bi-abdukci pro programy s ukazateli a seznamy
- [Broom](https://pajda.fit.vutbr.cz/rogalew/broom/-/tree/v0.0.1) -- první prototyp nástroje založený na separační logice a bi-abdukci pro programy s ukazateli, seznamy a nízko-úrovňovou manipulací s pamětí **FIT VUT**{: .label .label-fit }

- [VCC](https://www.microsoft.com/en-us/research/project/vcc-a-verifier-for-concurrent-c/) -- verifikace anotovaných programů v C [online playground](https://ondrik.github.io/vcc/)
- [Nagini](https://github.com/marcoeilers/nagini) -- verifikace anotovaných programů v Pythonu
- [ESC/Java2](https://web.archive.org/web/20231206163206/https://www.kindsoftware.com/products/opensource/escjava2/) -- verifikace anotovaných programů v Javě

- ...

### Automaty nad nekonečnými slovy

- [Spot](https://spot.lre.epita.fr/) -- knihovna a toolbox pro práci s automaty nad nekonečnými slovy, LTL formulemi, hrami, syntézu a model checking (včetně Jupyter bindingu pro interaktivní práci)
- [Ranker](https://github.com/vhavlena/ranker) -- nástroj pro rank-based komplementaci Büchiho automatů **FIT VUT**{: .label .label-fit }
- [Kofola](https://github.com/VeriFIT/kofola) -- nástroj pro decomposition-based komplementaci Büchiho automatů **FIT VUT**{: .label .label-fit }
- [GOAL](https://goal.im.ntu.edu.tw/wiki/doku.php) -- Java knihovna a GUI pro interaktivní práci s automaty nad nekonečnými slovy
- [Tempus Fugit](https://benkeks.itch.io/tempusfugit) -- počítačová hra učící základy temporální logiky LTL
- [LTL Tutor](https://ltl-tutor.xyz/) -- procvičování LTL

### BDD

- [CUDD](https://github.com/ivmai/cudd) -- knihovna pro práci s BDD a jejich variantami
- [BuDDy](https://github.com/jgcoded/BuDDy) -- knihovna pro práci s BDD
- [Sylvan](https://github.com/trolando/sylvan) -- knihovna pro práci s BDD a jejich variantami zaměřená na vícevláknové zpracování

### Analýza a verifikace neuronových sítí

- [alpha-beta-CROWN](https://github.com/Verified-Intelligence/alpha-beta-CROWN) -- založeno na aproximujících optimalizačních metodách s využitím efektivních výpočetních heuristik
- [Eran](https://github.com/eth-sri/eran) -- analýza robustnosti neuronových sítí s využitím abstraktní interpretace
- [DeepGame](https://github.com/TrustAI/DeepGame) -- verifikace neuronových sítí s využitím teorie her
- [Reluplex](https://github.com/guykatzz/ReluplexCav2017) -- verifikace neuronových sítí s využitím SMT

### Dynamická analýza, pokročilé testování

- [ANaConDA](https://www.fit.vut.cz/research/group/verifit/public/tools/anaconda/) -- nástroj pro dynamickou analýzu paralelních C/C++ programů na binární úrovni **FIT VUT**{: .label .label-fit }
- [Perun](https://github.com/Perfexionists/perun) -- nástroj pro dynamickou analýzu výkonnosti programů (využívající i statickou analýzu z jiných nástrojů), automatická detekce výkonnostních regresí, optimalizovaný profiling **FIT VUT**{: .label .label-fit }
- [RoadRunner](https://github.com/stephenfreund/RoadRunner) -- nástroj pro dynamickou analýzu paralelních Java programů
- [psharp-ql](https://github.com/suvamM/psharp-ql) -- testování paralelních programů řízené učením
- [Valgrind](https://valgrind.org/) -- dynamická analýza (založená na interpretaci) korektní práce s pamětí, vlákny, ...
- [Coyote](https://microsoft.github.io/coyote/) -- systematické testování (se snahou vybírat zajímavá proložení) paralelního kódu od firmy Microsoft, použito např. v rámci vývoje Microsoft Azure...

---

Připomínky k obsahu stránky posílejte na e-mail: [lengal@fit.vutbr.cz](mailto:lengal@fit.vutbr.cz)

© 2026 Ondřej Lengál, Tomáš Vojnar
{: .text-grey-dk-100 }
