
YAML oferece recursos avançados para criar documentos ainda mais poderosos e reutilizáveis. Aqui estão os principais:

## Âncoras e Referências

As âncoras (`&`) permitem definir um bloco de dados reutilizável, enquanto as referências (`*`) possibilitam reutilizá-lo em outros pontos do documento.

```yaml
defaults: &padrao
  host: "localhost"
  porta: 5432

banco_dados:
  principal: *padrao
  config: *padrao
  
```

No exemplo, o bloco `&padrao` é referenciado em `banco_dados` com o alias `*padrao`, evitando duplicidade de informações.

## Mesclagem ou Sobrescrita

É possível usar Mesclagem usando os caracteres `<<:` antes da Referência para adicionar mais campos ou sobrescrever os existentes.

```yaml
defaults: &padrao
  host: "localhost"
  porta: 5432
  
banco_dados: 
  principal:
    <<: *padrao  
    descricao: "Banco de Dados de transações" # adiciona campo 'descricao'
  config: 
    <<: *padrao
    porta: 5440 # sobrescreve valor para a chave 'porta'
    descricao: "Banco de Dados de configuração" # adiciona campo 'descricao'
```

Este é um exemplo simplificado que pode não ser a melhor abordagem em um cenário real, mas acredito que atenda ao propósito didático.

## Documentos Múltiplos

YAML permite incluir vários documentos em um único arquivo, separados por `---`. Isso é útil para agrupar diferentes conjuntos de dados.

```yaml
---
usuario:
  nome: "João"
  idade: 30
---
configuracao:
  tema: "escuro"
  idioma: "pt-BR"
```

Cada bloco entre `---` é tratado como um documento separado.

## Blocos Literais e Blocos Dobrados

Blocos literais (`|`) mantêm as quebras de linha no texto, enquanto blocos dobrados (`>`) convertem as quebras de linha em espaços.

### Bloco Literal

```yaml
descricao: |
  Este texto
  mantém as
  quebras de linha.
```

### Bloco Dobrado

```yaml
descricao: >
  Este texto será convertido
  em uma única linha.
```

## Tags Personalizadas para Tipos Específicos

YAML suporta tags para definir explicitamente o tipo de um dado. 
O principal objetivo de usar tags personalizadas no YAML é permitir que o parser YAML interprete corretamente tipos de dados específicos que não são suportados nativamente. 

Isso facilita a conversão entre YAML e estruturas de dados complexas em linguagens como Python, garantindo que a serialização e a desserialização sejam feitas corretamente.

### **Exemplo Prático**  
Sem tags personalizadas, um YAML contendo uma pessoa poderia ser apenas um dicionário:  
```yaml
pessoa:
  nome: "João"
  idade: 30
```
No Python, precisaríamos converter isso manualmente em um objeto `Pessoa`.  

Com tags personalizadas:  
```yaml
pessoa: !pessoa
  nome: "João"
  idade: 30
```
Agora, ao carregar esse YAML, o próprio Python pode criar um objeto `Pessoa`, sem conversões manuais.  

---

Esses recursos avançados tornam o YAML mais flexível e eficiente, permitindo criar documentos reutilizáveis e bem estruturados para projetos complexos.

