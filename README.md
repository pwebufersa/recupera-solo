# RECUPERA-SOLO

Apoio à decisão para recuperação de solos sódicos: diagnóstico, corretivo, dose,
custo e procedimento. Cálculo e orientação do professor Nildo Dias, preservados.

Site e aplicativo Android (APK) com o mesmo conteúdo. O APK funciona sem
internet.

## Abrir

- Site: <https://pwebufersa.github.io/recupera-solo/>
- APK: [RECUPERA-SOLO.apk](https://github.com/pwebufersa/recupera-solo/raw/main/app_android/RECUPERA-SOLO.apk),
  com [instruções do aplicativo](app_android/README.md).
- Relatório da Chamada Pepe Mujica: <https://pwebufersa.github.io/recupera-solo/relatorio_chamada_pepe_mujica.html>,
  com os documentos oficiais da chamada.
- Original, por registro histórico: <https://dapper-flan-955869.netlify.app/>

## Usar

1. O botão "Usar exemplo" carrega um caso pronto, e o botão "Nova análise" limpa os campos.
2. Os dados do solo devem ser informados, com vírgula ou ponto nos decimais.
3. Os corretivos devem ser marcados, e a pureza, informada. O preço é opcional.
4. O botão "Gerar diagnóstico" mostra classificação, dose, custo e procedimento.

## Campos

| Campo | Unidade | Faixa | Exemplo |
|---|---|---|---|
| pH (H₂O) | - | 0 a 14 | 9,2 |
| CEes | dS m⁻¹ | 0 a 50 | 2,4 |
| CTC | cmolc kg⁻¹ | 0,1 a 100 | 8,6 |
| Na⁺ trocável | cmolc kg⁻¹ | até a CTC | 7,0 |
| CaCO₃ | % | 0 a 100 | 1,5 |
| Densidade do solo | g cm⁻³ | 0,10 a 3,00 | 1,40 |
| Profundidade | cm | 1 a 300, inteiro | 60 |
| PST final | % | 0 a 100 | 10 |
| Área | ha | 0,01 a 10.000 | 1,0 |
| Pureza | % | 0,1 a 100 | 80 |
| Preço | R$/t | maior que zero | 410,00 |

Valor fora da faixa avisa durante a digitação e é recusado no envio. Letras não
entram nos campos numéricos.

## Resultado e limites

PST inicial, classificação, adequação de cada corretivo, dose teórica, prática e
comercial, custo e procedimento. A comparação de menor custo exige pureza e
preço em todos os corretivos selecionados.

Textura, drenagem e qualidade da água não entram no cálculo, como no original.
O programa não substitui recomendação agronômica.

## Preços

Consulta de 24/10/2026, por tonelada, sem frete. Cotações da Agrícola Gemelli
atualizadas em 16/01/2026.

| Corretivo | Granel | Bag |
|---|---:|---:|
| Gesso agrícola | R$ 410,00 | R$ 430,00 |
| Calcário dolomítico | R$ 255,00 | R$ 275,00 |
| Calcário calcítico | R$ 278,00 | R$ 298,00 |

Enxofre elementar 99%: R$ 7.998,00/t, anúncio do MF Rural em Dumont-SP.

No exemplo: gesso R$ 28.415,15/ha e enxofre R$ 86.843,13/ha.

## Testes

`npm ci` instala as dependências na raiz, e `npm test` roda os testes de cálculo
e de navegador. Os testes estão em [calc.test.js](testes/calc.test.js) e
[navegador.spec.js](testes/navegador.spec.js). O roteiro do teste com pessoas está
em [recupera_solo_teste_de_uso.docx](testes/recupera_solo_teste_de_uso.docx).

## Ferramentas

[app_android/gerar_app_android.ps1](app_android/gerar_app_android.ps1) usa Node.js, JDK e Android SDK globais quando as versões
servem ao build; caso contrário, instala tudo em `app_android/ferramentas`. O SDK global
só é aceito quando já contém a plataforma, o build-tools e o cmdline-tools
exigidos, para que nada seja instalado fora do repositório. A pasta fica fora do
controle de versão.

Diferenças em relação ao original: [COMPARACAO.md](comparacao/COMPARACAO.md).

## Artigo, dados e registro

- Artigo: [recupera_solo_artigo_v3.docx](artigo_cientifico/recupera_solo_artigo_v3.docx), versão mais recente com alterações rastreadas e comentários. Versões anteriores: [v0](artigo_cientifico/versoes/recupera_solo_artigo_v0.docx) e [v1](artigo_cientifico/versoes/recupera_solo_artigo_v1.docx).
- Relatório da chamada: [relatorio_chamada_pepe_mujica.html](https://pwebufersa.github.io/recupera-solo/relatorio_chamada_pepe_mujica.html), com edital, retificações, resultado final, FAQ e calendário da pós-graduação.
- Planilha dos testes: [recupera_solo_testes_uso.xlsx](artigo_cientifico/recupera_solo_testes_uso.xlsx).
- Questionário do INPI em branco: [recupera_solo_inpi_em_branco.docx](registro_software/recupera_solo_inpi_em_branco.docx).
- Questionário do INPI preenchido: [v1](registro_software/recupera_solo_inpi_preenchido_v1.docx) e [v2](registro_software/recupera_solo_inpi_preenchido_v2.docx).

## Autoria

### Orientação e apoio (2)

- [Nildo da Silva Dias](https://sigaa.ufersa.edu.br/sigaa/public/docente/portal.jsf?siape=1505717) - nildo@ufersa.edu.br (Departamento de Ciências Agronômicas e Florestais, Doutorado em Agronomia pela ESALQ/USP, pós-doutorado na Universidade da Califórnia Riverside, Professor Titular e Vice-Reitor, bolsista de produtividade do CNPq, manejo da salinidade e conservação de solo e água, orientação)
- [Francisco de Assis Pereira Vasconcelos de Arruda](https://sigaa.ufersa.edu.br/sigaa/public/docente/portal.jsf?siape=1817174) - xico@ufersa.edu.br (Departamento de Ciências Exatas e Tecnologia da Informação, Doutorado em Ciência da Computação pela UFCG, programação para internet, aplicativos móveis e processamento digital de imagens, apoio)

### Docentes (3)

- [Francisco Vanies da Silva Sá](https://ppgmsa.ufersa.edu.br/equipe/corpo-docente) - vanies@servidor.uepb.edu.br (UEPB, Departamento de Agrárias e Exatas, Doutorado em Fitotecnia pela UFERSA, ecofisiologia vegetal e tolerância a estresses hídrico e salino)
- [Miguel Ferreira Neto](https://sigaa.ufersa.edu.br/sigaa/public/docente/portal.jsf?siape=1546177) - miguel@ufersa.edu.br (Departamento de Ciências Agronômicas e Florestais, Doutorado em Irrigação e Drenagem pela ESALQ/USP, pós-doutorado em Fisiologia Vegetal pela UFC, eficiência no uso de água e nutrientes, tolerância à salinidade e manejo de solos salinos e sódicos)
- [Reginaldo Gomes Nobre](https://sigaa.ufersa.edu.br/sigaa/public/docente/portal.jsf?siape=1743293) - reginaldo.nobre@ufersa.edu.br (Departamento de Ciências Agronômicas e Florestais, Doutorado, estresse salino e hídrico, manejo solo-água-planta, fruticultura, hortaliças e qualidade da água)

### Pesquisadora (1)

- [Maria Valdiglezia de Mesquita Arruda](https://repositorio.ufersa.edu.br/items/c819c7b1-e52f-4e1c-9366-c19299c264b1) - valdigleziaarruda@yahoo.com.br (Departamento de Ciências Agronômicas e Florestais, Doutorado em Agronomia/Fitotecnia pela UFERSA, pós-doutoranda PDJ/CNPq no PPG Fitotecnia)

### [Discentes do PPMSA (6)](https://ppgmsa.ufersa.edu.br/)

- [Allysson Régis Praxedes Moreira](https://orcid.org/0009-0001-0189-8882) - allysson.moreira@alunos.ufersa.edu.br (Doutorado em Manejo de Solo e Água, orientador Reginaldo Gomes Nobre)
- [Cherlyson Cunha de Medeiros](https://npco2.ufersa.edu.br/equipe) - cherlyson.medeiros@alunos.ufersa.edu.br (Doutorado em Manejo de Solo e Água, orientador José Francismar de Medeiros)
- [Christian Douglas Michaud](https://orcid.org/0009-0007-0705-9733) - christian.michaud@alunos.ufersa.edu.br (Mestrado em Manejo de Solo e Água, orientador Miguel Ferreira Neto, linha de tratamento e uso agrícola de resíduos e seus impactos no solo e água)
- [Fernanda Ramos de Medeiros](https://orcid.org/0000-0002-7497-7995) - fernanda.medeiros@alunos.ufersa.edu.br (Doutorado em Manejo de Solo e Água, orientador Reginaldo Gomes Nobre)
- [Marcelo Augusto Costa Lima](https://openalex.org/A5151015788) - marcelo.lima@alunos.ufersa.edu.br (Mestrado em Manejo de Solo e Água, orientadora Jeane Cruz Portela)
- [Mayk Henrique Gomes de Oliveira](https://orcid.org/0000-0002-5030-1819) - mayk.oliveira@alunos.ufersa.edu.br (Doutorado em Manejo de Solo e Água, orientadora Jeane Cruz Portela, linha de modelagem ambiental e manejo do solo e água, mestrado anterior com adsorvente de resíduos de carnaúba)

### [Discentes do PGFITO (6)](https://ppgfito.ufersa.edu.br/)

- [Ali Othman](https://ppgfito.ufersa.edu.br/2024/02/22/estudante-da-siria-escolhe-ufersa-para-doutoramento-em-fitotecnia) - ali.othman@alunos.ufersa.edu.br (Doutorado em Agronomia e Fitotecnia, orientador Nildo da Silva Dias, estresse hídrico em plantas)
- [Fabio Jackson da Costa Vieira](https://openalex.org/A5065584671) - fabio.vieira19957@alunos.ufersa.edu.br (Mestrado em Fitotecnia, orientador Reginaldo Gomes Nobre, linha de conservação do solo e água, produção anterior sobre abelhas)
- [Leonardo Angelo Mendonça](https://orcid.org/0009-0004-8617-5203) - leonardo.mendonca@alunos.ufersa.edu.br (Mestrado em Fitotecnia, orientador Nildo da Silva Dias, pesquisa melão em sistema semi-hidropônico com água salina e ativo biodegradável)
- [Lucas Rodrigues Bezerra da Silva](https://orcid.org/0009-0002-4819-2710) - lucas.silva95234@alunos.ufersa.edu.br (Mestrado em Fitotecnia, orientador Reginaldo Gomes Nobre)
- [Rita de Cássia do Nascimento Medeiros-Sá](https://orcid.org/0009-0001-4828-4829) - rita.medeiros-sa@alunos.ufersa.edu.br (Mestrado em Fitotecnia, orientador José Francismar de Medeiros)
- [Thiago Rodrigues de Sá](https://openalex.org/A5007334134) - thiago.sa@alunos.ufersa.edu.br (Doutorado em Agronomia e Fitotecnia, orientador Reginaldo Gomes Nobre, linha de conservação do solo e água, dissertação anterior sobre sementes de jambu)
