# Plano de Ampliação do Código VIVA

## Status: Em Andamento (Fase 3 de 8)

### Novos Sintomas a Adicionar
- Arroto excessivo
- Vômito
- Distensão abdominal
- Cansaço ou fadiga
- Fraqueza
- Dor de cabeça
- Tontura
- Redução da disposição
- Boca seca
- Alteração do paladar
- Desejo reduzido por alimentos gordurosos
- Aversão a carnes (principalmente carne vermelha)

### Funcionalidades a Implementar

#### 1. Trocas de Receitas
- Cada receita deve ter 2-3 alternativas de troca
- Alternativas devem ter perfil nutricional similar
- Usuário clica em "Trocar receita" e vê as opções

#### 2. Rastreamento de Consumo Efetivo
- Cada refeição é clicável para marcar como consumida
- Ao clicar, a refeição é adicionada ao relatório diário
- Relatório soma calorias, proteína, carboidratos, gorduras, fibra
- Usuário pode ajustar quantidade consumida (porções)

#### 3. Abas Novas

##### Aba de Hidratação
- Calculadora de água ideal baseada em peso e atividade
- Registro diário de ingestão de água (em ml ou copos)
- Gráfico de progresso diário
- Meta de hidratação com indicador visual

##### Aba de Proteína
- Cálculo de proteína ideal (1.6-2.2g por kg de peso)
- Rastreamento de consumo de proteína do dia
- Indicador visual de progresso (barra de progresso)
- Sugestões de alimentos ricos em proteína

##### Aba de Peso Semanal
- Registro de peso uma vez por semana
- Gráfico de evolução (últimas 4-8 semanas)
- Tendência de perda/ganho de peso
- Avisos de segurança (perda muito rápida)

#### 4. Imagens Leves para Receitas
- Uma imagem representativa por receita
- Formato otimizado (WEBP ou JPEG comprimido)
- Tamanho máximo: 50KB por imagem
- Carregamento lazy para não sobrecarregar o app

### Dados Estruturados

#### Novo Schema de Receita
```typescript
interface Recipe {
  id: string;
  title: string;
  category: string;
  symptoms: string[]; // Sintomas que a receita alivia
  ingredients: string[];
  instructions: string;
  servings: number;
  nutrition: {
    calories: number;
    protein: number;
    carbs: number;
    fat: number;
    fiber: number;
  };
  image?: string; // URL da imagem
  swaps?: string[]; // IDs de receitas alternativas
}
```

#### Novo Schema de Diário
```typescript
interface DailyDiary {
  date: string; // YYYY-MM-DD
  meals: {
    recipeId: string;
    servings: number;
    timestamp: string;
  }[];
  water: {
    ml: number;
    timestamp: string;
  }[];
  weight?: number; // Registrado uma vez por semana
}
```

### Regras de Segurança

1. **Hidratação**: Avisar se consumo < 1.5L/dia ou > 4L/dia
2. **Proteína**: Avisar se consumo < 60% da meta
3. **Peso**: Avisar se perda > 1kg/semana (risco de desidratação)
4. **Calorias**: Não impor limite, apenas informar

### Próximas Etapas
1. ✅ Fase 3: Ampliar modelo de dados
2. ⏳ Fase 4: Adicionar imagens leves
3. ⏳ Fase 5: Implementar abas
4. ⏳ Fase 6: Atualizar quiz e recomendações
5. ⏳ Fase 7: Validar e testar
6. ⏳ Fase 8: Entregar versão final
