> **Nota:** l'original en portuguès és l'autoritat. Aquesta és una traducció al català.

**Idiomes:**

| 🇧🇷<br>**[Português](2026-12-05-identificabilidade-pluma.md)** | 🇮🇹<br>**[Italiano](2026-12-05-identificabilidade-pluma.it.md)** | 🇷🇺<br>**[Русский](2026-12-05-identificabilidade-pluma.ru.md)** | <a href="2026-12-05-identificabilidade-pluma.sco.md"><img alt="🏴󠁧󠁢󠁳󠁣󠁴󠁿 Scots" src="https://img.shields.io/badge/Scots-0065BF?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA2MCAzNiI%2BPHJlY3Qgd2lkdGg9IjYwIiBoZWlnaHQ9IjM2IiBmaWxsPSIjMDA2NUJGIi8%2BPHBhdGggZD0iTTAgMCBMNjAgMzYgTTYwIDAgTDAgMzYiIHN0cm9rZT0iI2ZmZiIgc3Ryb2tlLXdpZHRoPSI3Ii8%2BPC9zdmc%2B"></a> | 🇬🇧<br>**[English](2026-12-05-identificabilidade-pluma.en.md)** | 🇪🇸<br>**[Català](2026-12-05-identificabilidade-pluma.ca.md)** |
|:---:|:---:|:---:|:---:|:---:|:---:|

# Encèlad: per què la ploma no identifica per si sola la font del metà

**Nota de recerca independent, 5 de desembre de 2026.** Es tracta d'una il·lustració matemàtica, no d'una estimació de la química d'Encèlad, d'una simulació calibrada o d'evidència de vida.

## La pregunta

Com es pot comprovar si el metà de la ploma prové d'un estoc antic, de producció actual o d'ambdós, quan la transferència de l'oceà a l'espai pot afavorir els gasos de maneres diferents? Cal predir les mesures de la ploma per a cada hipòtesi, no comparar directament una concentració oceànica amb l'abundància observada per la Cassini.

[Fifer, Catling i Toner (2022)](https://doi.org/10.3847/PSJ/ac7a9f) examinen models diferents d'exsolució i condensació; la [tesi de Fifer (2025), capítol 3](https://digital.lib.washington.edu/researchworks/bitstreams/3d479c3b-8fc1-4d27-ad45-87d90640fac7/download) mesura la transferència de CO₂ i N₂ en condicions de laboratori rellevants, no de CH₄ o H₂. La possibilitat que el N₂ serveixi com a anàleg qualitatiu no proporciona, sense validació, un factor quantitatiu per a aquests dos gasos.

## Un exemple de no-identificabilitat

Suposem, només per explorar l'estructura del problema, que els fluxos gasosos que arriben a la ploma satisfan les relacions simplificades

\[
J_M = a_M C_M, \qquad J_H = a_H C_H,
\]

en què \(M\) designa CH₄, \(H\) designa H₂, \(C_i>0\) representa una concentració efectiva al reservori i \(a_i>0\) reuneix àrea i eficiència de transport. Aquesta llei lineal és **una hipòtesi il·lustrativa**, no una equació validada per a Encèlad. Les unitats de \(a_i\) depenen de les unitats adoptades per al flux i la concentració.

Per a qualsevol parell de constants positives \(s_M,s_H\), substituir cada \(C_i\) per \(s_iC_i\) i cada \(a_i\) per \(a_i/s_i\) manté exactament els dos fluxos \(J_M\) i \(J_H\). El mateix passa amb la seva raó. Per tant, fins i tot dades perfectes de dos fluxos no determinarien per separat les quatre incògnites en aquesta versió del problema. La raó \(J_H/J_M\) es calcula a partir dels mateixos dos fluxos: per si sola, no afegeix una tercera observació independent.

La conclusió és limitada: **és una degeneració d'aquest model simplificat**, no una prova que tots els models possibles siguin irresolubles. En escenaris realistes, la saturació, l'exsolució multifàsica, la composició, l'aigua condensada, els reservoris, la variació temporal i dades addicionals poden introduir altres restriccions o altres ambigüitats.

També podem escriure \(C_M=C_{\mathrm{antic}}+C_{\mathrm{actual}}\) com a descomposició comptable hipotètica de dues contribucions no negatives. En una única mostra, el mateix total pot resultar de moltes reparticions: la mesura del total no identifica automàticament la fracció antiga o actual. Una repartició exigiria definir el model de mescla, l'edat de residència, el fraccionament i la producció/pèrdua, així com mesures addicionals sensibles a aquestes diferències.

## Proper test falsable

1. Mesurar en laboratori la transferència de CH₄, H₂ i N₂ en el mateix muntatge, sota intervals declarats de pressió, temperatura, salinitat i agitació; registrar àrea, formació de bombolles, control instrumental i incerteses. L'experiment comprovaria la utilitat quantitativa de l'anàleg, no comprovaria les condicions reals de l'oceà.
2. Acoblar models concurrents per a fonts, estoc, clatrats, exsolució i condensació a prediccions conjuntes de gas i grans, amb hipòtesis i límits instrumentals explícits. Comparar intervals superposats, no només les corbes millor ajustades.
3. Investigar observables addicionals, com isòtops de CH₄ i CO₂, D/H en metà i gasos nobles. [Mousis et al. (2009)](https://iopscience.iop.org/article/10.1088/0004-637X/701/1/L39/pdf) proposen diferències entre escenaris d'origen dels volàtils, condicionades a un model de formació; les seves raons per a l'interior no són mesures de la ploma. La predicció observable exigeix transportar aquestes raons a través de fases i reservoris.
4. Confrontar prediccions amb una línia de base abiòtica, controls de contaminació i repetició, distingint detecció, límit superior i valors no mesurats. [Higgins et al. (2026)](https://doi.org/10.1038/s41550-026-02893-8) ressalten l'ambigüitat de biosenyals aïllats davant de processos abiòtics incerts.

Un resultat futur que restringeixi la mescla continua sent inferència condicional: ni el CH₄, ni un únic parell d'isòtops, ni l'existència d'un bon ajust constitueixen detecció d'organismes.
