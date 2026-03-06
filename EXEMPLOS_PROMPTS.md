# Exemplos de Prompts para Palestra - Sistema de Gestão Escolar

## **Chain of Thought (CoT) - Cadeia de Pensamento**

### **Exemplo 1: Implementar Paginação na Tabela de Estudantes**

**Prompt:**

```
Preciso implementar paginação na tabela de estudantes. Vou pensar passo a passo:

1. Primeiro, preciso entender como a API retorna dados paginados
2. Depois, preciso criar um componente de paginação
3. Em seguida, integrar com o estado da URL para manter a página atual
4. Por fim, atualizar a query para usar os parâmetros de paginação

Vamos começar analisando a API atual...
```

**Resposta do AI:**

```
Vou analisar o código atual e implementar a paginação passo a passo:

**Passo 1: Analisar a API atual**
Vejo que a função `listStudents` está comentada para paginação. Preciso descomentá-la e ajustar os parâmetros.

**Passo 2: Criar componente de paginação**
Vou usar o componente Pagination que já está comentado no código.

**Passo 3: Integrar com URL**
Já existe `useSearchParams` para gerenciar estado na URL.

**Passo 4: Implementar**
```

**Resultado:** O AI segue uma sequência lógica, explicando cada decisão antes de implementar.

---

## **Skeleton of Thought (SoT) - Esqueleto de Pensamento**

### **Exemplo 2: Criar Sistema de Filtros Avançados**

**Prompt:**

```
Crie um sistema de filtros avançados para a tabela de estudantes com:
- Filtro por curso
- Filtro por período
- Filtro por status
- Busca por texto

Estrutura:
1. Componente de filtros
2. Lógica de filtros
3. Integração com API
4. Estado na URL
```

**Resposta do AI:**

````
**Estrutura do Sistema de Filtros:**

```typescript
// 1. Componente de filtros
const AdvancedFilters = () => {
  // Campos de filtro
  // Lógica de aplicação
  // Reset de filtros
}

// 2. Lógica de filtros
const applyFilters = (students, filters) => {
  // Filtro por curso
  // Filtro por período
  // Filtro por status
  // Busca por texto
}

// 3. Integração com API
const filteredStudentsQuery = useQuery({
  queryKey: ["students", filters],
  queryFn: () => listStudents(filters)
})

// 4. Estado na URL
const [searchParams, setSearchParams] = useSearchParams()
````

**Resultado:** O AI fornece um esqueleto/estrutura antes de implementar detalhes.

---

## **Tree of Thought (ToT) - Árvore de Pensamento**

### **Exemplo 3: Implementar Sistema de Notificações**

**Prompt:**

```
Implemente um sistema de notificações para o app escolar. Considere diferentes abordagens e escolha a melhor.
```

**Resposta do AI:**

```
Vou explorar diferentes abordagens para o sistema de notificações:

**Abordagem 1: Toast Notifications (Sonner)**
✅ Já existe no projeto
✅ Fácil implementação
❌ Limitado para notificações complexas

**Abordagem 2: Sistema de Notificações Persistente**
✅ Notificações ficam salvas
✅ Histórico completo
❌ Mais complexo de implementar

**Abordagem 3: Híbrido (Toast + Persistente)**
✅ Melhor dos dois mundos
✅ Flexível para diferentes tipos
❌ Requer mais desenvolvimento

**Decisão:** Vou implementar a Abordagem 3 (Híbrido) porque:
- Toast para feedback imediato
- Sistema persistente para notificações importantes
- Escalável para futuras funcionalidades

**Implementação:**
```

**Resultado:** O AI explora múltiplas opções, avalia prós/contras e justifica a escolha.

---

## **Self-Consistency - Auto-Consistência**

### **Exemplo 4: Validação de Formulário de Estudante**

**Prompt:**

```
Crie um formulário de cadastro de estudante com validações robustas e tratamento de erros.
```

**Resposta do AI:**

````
Vou criar o formulário com múltiplas abordagens de validação para garantir consistência:

**Abordagem 1: Validação com Zod (Schema)**
```typescript
const studentSchema = z.object({
  name: z.string().min(2, "Nome deve ter pelo menos 2 caracteres"),
  email: z.string().email("Email inválido"),
  cpf: z.string().regex(/^\d{11}$/, "CPF deve ter 11 dígitos"),
  birthDate: z.string().refine(date => new Date(date) < new Date(), "Data inválida")
})
````

**Abordagem 2: Validação com React Hook Form**

```typescript
const {
  register,
  handleSubmit,
  formState: { errors },
} = useForm({
  resolver: zodResolver(studentSchema),
});
```

**Abordagem 3: Validação Customizada**

```typescript
const validateStudent = (data) => {
  const errors = {};

  if (!data.name || data.name.length < 2) {
    errors.name = "Nome deve ter pelo menos 2 caracteres";
  }

  if (!data.email || !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(data.email)) {
    errors.email = "Email inválido";
  }

  return errors;
};
```

**Verificação de Consistência:**

- Todas as abordagens validam os mesmos campos
- Mensagens de erro são consistentes
- Validações seguem as mesmas regras de negócio
- Tratamento de erros é uniforme

**Implementação Final:**
Vou usar Zod + React Hook Form para máxima robustez e consistência.

```

**Resultado:** O AI implementa múltiplas abordagens e verifica que todas são consistentes entre si.

---

## **Resumo dos Padrões**

| Tipo de Prompt | Característica | Quando Usar |
|---|---|---|
| **Chain of Thought** | Pensamento sequencial e lógico | Problemas complexos que precisam de raciocínio passo a passo |
| **Skeleton of Thought** | Estrutura antes da implementação | Quando você quer ver o "esqueleto" da solução primeiro |
| **Tree of Thought** | Múltiplas opções e decisões | Escolhas arquiteturais ou quando há várias abordagens possíveis |
| **Self-Consistency** | Múltiplas implementações para verificar consistência | Validações, testes ou quando a consistência é crítica |

## **Dicas para Usar na Palestra**

1. **Chain of Thought**: Mostre como o AI "pensa" antes de codificar
2. **Skeleton of Thought**: Demonstre planejamento antes da implementação
3. **Tree of Thought**: Ilustre tomada de decisão baseada em análise
4. **Self-Consistency**: Mostre como garantir qualidade através de múltiplas abordagens

Cada tipo tem seu momento ideal de uso e pode ser combinado para resultados ainda melhores!
```
