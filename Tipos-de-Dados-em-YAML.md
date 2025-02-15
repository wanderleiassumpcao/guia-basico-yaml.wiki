
YAML suporta uma ampla variedade de tipos de dados que permitem representar informações de forma clara e estruturada. Abaixo, detalho os principais tipos de dados e como utilizá-los:

## Strings, Números e Booleanos

### Strings
Strings podem ser representadas de forma simples ou com aspas. Aspas são opcionais, exceto quando a string contém caracteres especiais ou espaços no início/fim.

```yaml
simples: string sem aspas
com_aspas_duplas: "string com aspas duplas"
com_aspas_simples: 'string com aspas simples'
```

Strings podem ser delimitadas por aspas simples (`'`) ou duplas (`"`). 
As aspas simples preservam o texto literalmente, enquanto as aspas duplas permitem sequências de escape, como \n (nova linha), \t (tabulação) e \" (aspas duplas), entre outras.

### Números
YAML suporta inteiros e números de ponto flutuante.

```yaml
inteiro: 42
ponto_flutuante: 3.14
```

### Booleanos
Valores booleanos podem ser representados como `true`/`false` ou `yes`/`no` (insensível a maiúsculas).

```yaml
ativo: true
valido: yes
```

## Nulo
O tipo `null` é usado para indicar valores ausentes ou indefinidos. Pode ser representado como `null`, `~` ou deixar o valor em branco.

```yaml
campo_vazio: null
outro_campo: ~
campo_sem_valor:
```
## Data e Hora

### Data

O YAML aceita datas no formato `AAAA-MM-DD`.

```yaml
data_simples: 2024-02-12
```

### Hora

YAML também permite representar apenas o horário. Use o formato `HH:MM:SS`.

```yaml
horario: 15:30:00
```

## Listas ou Sequências

Listas (ou sequências) são representadas usando hifens (`-`).

```yaml
frutas:
  - Abacaxi
  - Banana
  - Laranja
```

## Mapas ou Dicionários

Mapas (ou dicionários) são usados para associar chaves a valores, representados no formato `chave: valor`.

```yaml
usuario:
  nome: "João"
  idade: 30
  ativo: true
```

Mapas podem ser aninhados para criar estruturas hierárquicas mais complexas:

```yaml
configuracao:
  banco_dados:
    host: "localhost"
    porta: 5432
  aplicacao:
    modo: "producao"
```

### Listas de Mapas

```yaml
usuarios:
  - nome: "João"
    idade: 30
  - nome: "Maria"
    idade: 25
```

### Mapas de Listas

```yaml
usuarios:
  administradores:
    - "João"
    - "Maria"
  supervisores:
    - "Mônica"
    - "Miguel"
    - "Eva"	
```

---

Com esses tipos de dados, YAML é capaz de representar informações de maneira flexível e organizada, atendendo a diferentes cenários e necessidades.

