# ForgeGUI Mobile Studio 3.9.1

Editor 3D independente e experimental para Android.

## Novidades 3.3.0
- 500 ferramentas catalogadas em 25 módulos, com pesquisa e filtros.
- Ferramentas de construção, cenário, materiais, transformação, organização, câmera, personagens, animação visual, física visual, caminhos, inspeção e projeto.
- Ações variam entre operações funcionais no editor e auxiliares/visuais.

## APK
Este ZIP contém o código-fonte e a configuração para gerar um APK de depuração pelo GitHub Actions. O APK ainda precisa ser compilado e testado.

## Limitações
Não é um produto oficial da Roblox, não oferece compatibilidade completa com Roblox Studio e não executa scripts Luau.


## Versão 3.4.0
- Catálogo ampliado de 500 para 1.500 sistemas catalogados.
- 50 novos módulos com 20 ferramentas cada.
- Pesquisa e filtro por módulo abrangem os 1.500 itens.
- As novas ferramentas incluem criação de peças, composição, paletas, materiais, organização, centralização e inspeção.
- Algumas ferramentas são auxiliares ou visuais; isto não transforma o projeto em um motor completo nem adiciona execução de Luau.
- Versão Android: 3.4.0 (versionCode 340).


## Versão 3.5.0
- Catálogo ampliado de 1.500 para 3.500 sistemas catalogados.
- 2.000 novos itens em 100 módulos adicionais, com 20 ferramentas por módulo.
- Pesquisa e filtro abrangem os 3.500 itens.
- Novos grupos incluem interiores, transportes, ambientes naturais, arquitetura, indústria, fantasia, modelagem, materiais e produtividade.
- Algumas ferramentas são auxiliares ou visuais; o catálogo não representa 3.500 sistemas completos de simulação nem adiciona execução de Luau.
- Versão Android: 3.5.0 (versionCode 350).


## Versão 3.6.0
- Catálogo ampliado de 3.500 para 13.500 sistemas catalogados.
- 10.000 novos itens distribuídos em 500 módulos adicionais, com 20 ferramentas por módulo.
- Pesquisa e filtros abrangem os 13.500 itens.
- Módulos adicionais cobrem construção, arquitetura, urbanismo, interiores, paisagismo, natureza, geologia, oceanografia, transportes, indústria, engenharia, tecnologia, fantasia, história, aventura, esportes, comércio, educação, cultura, infraestrutura e cenografia.
- Algumas ferramentas são auxiliares ou visuais; o catálogo não representa 13.500 sistemas completos de simulação nem adiciona execução de Luau.
- Versão Android: 3.6.0 (versionCode 360).


## Versão 3.7.0
- Catálogo ampliado de 13.500 para 113.500 sistemas catalogados.
- 100.000 novos itens em 5.000 módulos adicionais, com 20 ferramentas por módulo.
- Pesquisa textual por ferramenta e filtro textual por módulo.
- Lista paginada em blocos de 100 itens para reduzir a carga inicial no Android.
- Os novos módulos cobrem construção, arquitetura, urbanismo, interiores, paisagismo, natureza, geologia, oceanografia, transportes, aviação, navegação, indústria, engenharia, tecnologia, fantasia, história, aventura, esportes, comércio, educação, cultura, entretenimento, infraestrutura e cenografia.
- Algumas ferramentas são auxiliares ou visuais; o catálogo não representa 113.500 sistemas completos de simulação nem adiciona execução de Luau.
- Versão Android: 3.7.0 (versionCode 370).


## Versão 3.8.0
- Catálogo ampliado com 100.000.000 de entradas virtuais adicionais, geradas sob demanda.
- Total teórico: 100.113.500 ferramentas catalogadas (13.500 anteriores + 100 milhões virtuais).
- As entradas virtuais usam 100 domínios, 50 contextos, 1.000 variações e 20 ações reutilizáveis.
- Paginação e pesquisa trabalham sob demanda; o projeto não armazena 100 milhões de objetos individualmente.
- As ações são modelos reutilizáveis e algumas são auxiliares/visuais; não representam 100 milhões de sistemas independentes completos nem adicionam execução de Luau.
- Versão Android: 3.8.0 (versionCode 380).


## Versão 3.8.1 — 100 sistemas individuais
- Inclui 100 funções JavaScript distintas, com implementações próprias.
- Módulos: Construção, Transformação, Materiais, Organização, Inspeção e Câmera/visualização.
- Cada item possui identificador, nome, função dedicada e botão Executar.
- Ações alteram objetos, materiais, organização, câmera ou exibem diagnósticos da cena.
- As funções são ferramentas do editor; não são 100 motores de jogo independentes.
- Versão Android: 3.8.1 (versionCode 381).


## Versão 3.9.0 — catálogo virtual de 100 trilhões
- Adicionadas 100.000.000.000.000 entradas virtuais catalogadas.
- Combinação determinística de 100 áreas, 50 contextos, 1.000.000.000 variações e 20 ações.
- Pesquisa por área, contexto ou ação e paginação de 100 resultados.
- As entradas são geradas sob demanda e não são armazenadas individualmente.
- As ações executam operações reutilizáveis no editor; não representam 100 trilhões de sistemas independentes programados individualmente.
- Versão Android: 3.9.0 (versionCode 390).
\n\n## Correção 3.9.1 — estrutura Android e compilação\n- Estrutura do projeto organizada na raiz do repositório, com a pasta `app/` e seus subdiretórios preservados.\n- Workflow atualizado para `setup-android@v4`.\n- Gradle fixado em 8.9, compatível com Android Gradle Plugin 8.7.3.\n- Esta atualização prepara a compilação; o APK ainda precisa ser gerado com sucesso no GitHub Actions e instalado/testado em um dispositivo.\n