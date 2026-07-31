# Integração do acervo Código VIVA

- [x] Extrair textos, títulos, ingredientes, modos de preparo e tabelas dos sete arquivos Word.
- [x] Inventariar receitas e identificar conteúdos complementares, duplicidades e campos ausentes.
- [x] Substituir referências de Código Metabólico/CM por Código VIVA sem alterar nomes comuns de alimentos.
- [x] Normalizar porções e nutrientes informados: energia, proteínas, carboidratos, gorduras, fibras e sódio.
- [x] Preservar avisos de que valores nutricionais são estimativas e não substituem avaliação profissional.
- [x] Integrar o catálogo pesquisável por refeição, sintoma, textura e tempo de preparo.
- [x] Criar tela de detalhes com ingredientes, preparo, porções, substituições e tabela nutricional.
- [x] Permitir selecionar a receita e a quantidade de porções consumidas no dia.
- [x] Somar nutrientes selecionados sem inventar valores ausentes.
- [x] Gerar relatório diário com itens consumidos, porções, totais estimados e opção de impressão.
- [x] Persistir seleção e histórico no armazenamento local do navegador.
- [x] Validar cálculos, TypeScript, build, desktop e mobile.
- [ ] Criar checkpoint final e entregar a versão atualizada.

## Ampliação solicitada

- [x] Recontar todos os títulos de receitas e preparos dos sete documentos, discriminados por arquivo e categoria.
- [x] Identificar receitas omitidas, blocos não classificados, índices sem corpo e possíveis duplicidades.
- [x] Importar toda receita completa localizada e atualizar a contagem exibida no app.
- [ ] Criar opções de troca relevantes dentro de cada refeição e sintoma.
- [ ] Tornar cada refeição planejada marcável como efetivamente consumida.
- [ ] Somar apenas os itens marcados no relatório diário de calorias e nutrientes.
- [x] Adicionar registro de ingestão de água e histórico diário.
- [x] Implementar calculadora educativa de hidratação com alertas e possibilidade de ajuste profissional.
- [x] Adicionar meta educativa de proteína, consumo acumulado e progresso diário.
- [x] Adicionar registro semanal de peso e visualização da evolução.
- [ ] Incluir arroto excessivo, vômito, distensão abdominal e os demais sintomas relatados.
- [ ] Criar imagens representativas leves e reutilizáveis por família culinária, sem inflar o carregamento do app.
- [ ] Exibir imagem representativa em cada cartão e ficha de receita.
- [x] Validar cálculos, cobertura do acervo, persistência, acessibilidade e responsividade.
- [ ] Criar novo checkpoint e entregar a versão ampliada.

## Correção urgente da contagem exibida

- [x] Localizar todas as fontes de receitas usadas pela interface e todas as ocorrências do número 147.
- [x] Comparar os IDs do catálogo antigo, do catálogo extraído e dos sete arquivos Word.
- [x] Corrigir a exportação principal para carregar todas as receitas completas, sem duplicatas.
- [x] Preservar a separação dos lanches em comum, pré-treino e pós-treino.
- [x] Exibir na tela a contagem total e a distribuição real por categoria.
- [x] Validar busca, filtros, detalhes, recomendações e rotas com o catálogo corrigido.
- [ ] Capturar evidências visuais e salvar uma nova versão estável.

## Painel corporal e metas diárias

- [x] Auditar os componentes existentes de hidratação, proteína, peso e persistência local.
- [x] Criar perfil persistente com peso, altura e metas ajustáveis.
- [x] Implementar calculadora educativa de hidratação com fórmula e ressalvas transparentes.
- [x] Calcular a faixa proteica diária de 1,6 a 1,8 g por quilo de peso.
- [x] Comparar a proteína consumida no diário com a faixa calculada.
- [x] Permitir registrar no máximo um peso principal por semana, com edição consciente.
- [x] Exibir histórico e tendência semanal de peso sem julgamentos ou promessas clínicas.
- [x] Integrar o painel à navegação e aos resumos existentes.
- [x] Validar cálculos, persistência, estados vazios, acessibilidade e responsividade.
- [ ] Salvar checkpoint e entregar a versão atualizada.

## Progresso diário e sugestões proteicas

- [x] Auditar os campos nutricionais e categorias das receitas disponíveis para recomendação.
- [x] Exibir percentual consumido, quantidade restante e estado da meta de água.
- [x] Exibir percentual consumido, quantidade restante e posição dentro da faixa proteica.
- [x] Criar seleção determinística de receitas com proteína informada, sem dados inventados.
- [x] Priorizar sugestões que se aproximem do déficit proteico e variar os momentos alimentares.
- [x] Mostrar proteína por porção e contribuição estimada de cada sugestão para a meta.
- [x] Integrar ações das sugestões à biblioteca e ao diário alimentar.
- [x] Remover dos cartões qualquer área vazia reservada a imagem e redistribuir título, proteína, preparo e ação.
- [x] Confirmar que a biblioteca não carrega mídia desnecessária e mantém o carregamento leve.
- [x] Validar cálculos, estados sem peso, estados com meta atingida e responsividade.
- [ ] Salvar checkpoint e entregar a versão atualizada.

## Padronização global das fichas de receita

- [x] Medir em quantas receitas o texto bruto repete ingredientes, preparo ou nutrição.
- [x] Catalogar marcadores editoriais e emojis que invadiram campos estruturados.
- [x] Definir uma única ordem de exibição: resumo, nutrição, ingredientes, preparo e observações essenciais.
- [x] Criar normalizador determinístico que preserve dados úteis e remova blocos duplicados.
- [x] Aplicar a normalização às 226 receitas sem alterar IDs, categorias ou valores nutricionais.
- [x] Remover do cabeçalho qualquer cópia de ingredientes, preparo, substituições ou dicas já exibidas abaixo.
- [x] Reduzir emojis decorativos em títulos, rótulos e textos importados.
- [x] Validar automaticamente todas as receitas quanto a duplicações, campos vazios e conteúdo excessivo.
- [x] Verificar visualmente fichas de todas as sete categorias no desktop e no celular.
- [ ] Salvar checkpoint e entregar a versão padronizada.
