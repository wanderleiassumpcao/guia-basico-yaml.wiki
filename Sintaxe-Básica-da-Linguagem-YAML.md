
A sintaxe do YAML é projetada para ser simples e legível, facilitando a criação de documentos estruturados de forma hierárquica. Abaixo, exploramos os principais elementos da sintaxe:

## Indentação e Estrutura Hierárquica

YAML usa espaços para definir a hierarquia dos dados, em vez de chaves ou colchetes. A indentação é obrigatória e deve ser consistente (geralmente dois espaços por nível). Exemplos:

```yaml
usuario:
  nome: "João"
  idade: 30
  endereço:
    cidade: "São Paulo"
    estado: "SP"
```

Neste exemplo, as chaves "nome", "idade" e "endereço" pertencem ao mapa "usuario", e "cidade" e "estado" pertencem ao mapa "endereço".

## Comentários

Comentários são indicados com o símbolo `#` e podem ser usados para anotações ou explicações no código. Eles não são processados pelo interpretador YAML. Exemplo:

```yaml
# Dados do usuário
usuario:
  nome: "João"  # Nome completo
  idade: 30     # Idade em anos
```

---

Essa é a base da sintaxe do YAML. Com essa estrutura simples, é possível criar documentos claros e bem organizados para diversas finalidades.

