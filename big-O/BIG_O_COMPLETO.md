# 📊 Big O Notation - Guia Completo

## O que é Big O?

**Big O trata sobre escalabilidade, não necessariamente performance.**

👉 Big O descreve como um algoritmo escala conforme o tamanho da entrada (input) aumenta.

---

## 📌 Conceitos Fundamentais

### Complexidade Temporal
- **O que é:** Tempo de execução de um algoritmo (runtime)
- **Foco:** Quantas operações são feitas em função do input

### Complexidade Espacial
- **O que é:** Quanto de memória adicional é necessária alocar
- **Foco:** Espaço de armazenamento extra (não conta a entrada original)

### ⚠️ Regra de Ouro
**Sempre consideramos o PIOR CENÁRIO possível!**

---

## 📈 Notações de Big O

### Tabela Comparativa

| Notação | Nome | Crescimento | Exemplo |
|---------|------|------------|---------|
| **O(1)** | Constante | Plano | Array access |
| **O(log n)** | Logarítmico | Muito lento | Binary search |
| **O(n)** | Linear | Linear | Linear search |
| **O(n log n)** | Linearítmico | Moderado | Merge sort, Quick sort |
| **O(n²)** | Quadrático | Rápido | Bubble sort, Selection sort |
| **O(n³)** | Cúbico | Muito rápido | Triple nested loop |
| **O(2ⁿ)** | Exponencial | Explosivo | Fibonacci recursivo |
| **O(n!)** | Fatorial | Catastrófico | Permutações |

---

## 🎯 Análise Detalhada de Cada Notação

---

### 1️⃣ **O(1) - Tempo Constante**

Operação leva o **mesmo tempo** independentemente do tamanho da entrada.

#### 📊 Gráfico Visual:
```
Tempo
  |
  |────────────────── O(1)
  |
  |__________________ Input (n)
```

#### 💡 Exemplo Prático:

```javascript
// Acessar elemento específico em um array
const array = [10, 20, 30, 40, 50];

function getFirstElement(arr) {
  return arr[0]; // ✅ O(1) - acessa direto o índice
}

// Input: [1, 2, 3] → 1 operação
// Input: [1, 2, 3, ..., 1000000] → 1 operação (SEMPRE!)
```

#### 📋 Outro Exemplo:

```python
# Hash table lookup
usuario = {"id": 1, "nome": "João"}
print(usuario["nome"])  # O(1) - acesso direto

# Declarar uma constante
max_elementos = 15
print(max_elementos)  # O(1)
```

#### 💾 Complexidade Espacial O(1):

```javascript
// Encontrar os 15 maiores elementos em array com 1 MILHÃO de dados
function get15Largest(arr) {
  let result = new Array(15); // Sempre 15 espaços!
  // ... processamento
  return result; // ✅ O(1) no espaço
}

// Array com 1.000 elementos → 15 espaços de memória
// Array com 1.000.000 elementos → 15 espaços de memória (SEMPRE!)
```

---

### 2️⃣ **O(log n) - Logarítmico**

📌 **Conforme o input aumenta, o tempo NÃO aumenta tão rápido quanto o input.**

#### 📊 Gráfico Visual:
```
Tempo
  |     
  |  /
  | /
  |/___________________________
  |__________________ Input (n)
  
O(log n) = cresce muito devagar!
```

#### 🧮 Exemplos de Crescimento:

| Input (n) | log₂(n) | Operações |
|-----------|---------|-----------|
| 10 | 3.32 | ~3 |
| 20 | 4.32 | ~4 |
| 40 | 5.32 | ~5 |
| 100 | 6.64 | ~7 |
| 1.000 | 9.97 | ~10 |
| 1.000.000 | 19.93 | ~20 |

💥 **Massivo vs. Rápido:** 1 milhão de elementos = apenas ~20 operações!

#### 💡 Exemplo: Binary Search

```javascript
// Array DEVE estar ORDENADO
const sortedArray = [2, 5, 8, 12, 16, 23, 38, 45, 56, 67, 78];

function binarySearch(arr, target) {
  let left = 0;
  let right = arr.length - 1;
  
  while (left <= right) {
    let mid = Math.floor((left + right) / 2);
    
    if (arr[mid] === target) {
      return mid; // Encontrou!
    } else if (arr[mid] < target) {
      left = mid + 1; // Busca à direita
    } else {
      right = mid - 1; // Busca à esquerda
    }
  }
  return -1; // Não encontrou
}
```

#### 🎬 Simulação:
```
Array: [2, 5, 8, 12, 16, 23, 38, 45, 56, 67, 78]
Buscar: 45

Iteração 1: left=0, right=10, mid=5 → arr[5]=23 < 45 → left=6
Iteração 2: left=6, right=10, mid=8 → arr[8]=56 > 45 → right=7
Iteração 3: left=6, right=7, mid=6 → arr[6]=38 < 45 → left=7
Iteração 4: left=7, right=7, mid=7 → arr[7]=45 = 45 ✅ ENCONTRADO!

Total: 4 operações para buscar em 11 elementos
```

---

### 3️⃣ **O(n) - Linear**

⏱️ **O tempo ESCALA junto com o input.**

#### 📊 Gráfico Visual:
```
Tempo
  |                          •
  |                     •
  |                •
  |           •
  |      •
  | •
  |______________________________ Input (n)
```

#### 💡 Exemplo: Linear Search

```javascript
const array = [15, 3, 9, 22, 7, 45, 11, 5];

function linearSearch(arr, target) {
  for (let i = 0; i < arr.length; i++) { // Loop por TODOS elementos
    if (arr[i] === target) {
      return i;
    }
  }
  return -1;
}

// array.length = 8 → até 8 comparações
// array.length = 1000 → até 1000 comparações
// array.length = 1000000 → até 1.000.000 comparações
```

#### 📋 Exemplos Mais:

```javascript
// Somar todos elementos
function sumArray(arr) {
  let sum = 0;
  for (let i = 0; i < arr.length; i++) { // O(n)
    sum += arr[i];
  }
  return sum;
}

// Encontrar o maior elemento
function findMax(arr) {
  let max = arr[0];
  for (let i = 1; i < arr.length; i++) { // O(n)
    if (arr[i] > max) {
      max = arr[i];
    }
  }
  return max;
}
```

#### 💾 Complexidade Espacial O(n):

```javascript
// Copiar array
function copyArray(arr) {
  const copy = [];
  for (let i = 0; i < arr.length; i++) { // Espaço = O(n)
    copy.push(arr[i]);
  }
  return copy;
}

// Se input tem 1000 elementos → novo array com 1000 elementos
// Se input tem 1000000 elementos → novo array com 1000000 elementos
```

---

### 4️⃣ **O(n log n) - Linearítmico**

⚡ **Algoritmos de sorting "bons" usam O(n log n)**

#### 📊 Gráfico Visual:
```
Tempo
  |                              •
  |                        •
  |                  •
  |            •
  |      •
  | •
  |______________________________ Input (n)
  
O(n log n) = entre O(n) e O(n²)
```

#### 💡 Exemplo: Merge Sort (Divide and Conquer)

```javascript
function mergeSort(arr) {
  // Base case
  if (arr.length <= 1) return arr;
  
  // Divide
  const mid = Math.floor(arr.length / 2);
  const left = arr.slice(0, mid);
  const right = arr.slice(mid);
  
  // Conquer (recursivamente) → O(log n) níveis
  const sortedLeft = mergeSort(left);
  const sortedRight = mergeSort(right);
  
  // Combine → O(n) para cada nível
  return merge(sortedLeft, sortedRight);
}

function merge(left, right) {
  const result = [];
  let i = 0, j = 0;
  
  while (i < left.length && j < right.length) {
    if (left[i] <= right[j]) {
      result.push(left[i++]);
    } else {
      result.push(right[j++]);
    }
  }
  
  return result.concat(left.slice(i)).concat(right.slice(j));
}
```

#### 🎬 Simulação:

```
Array original: [38, 27, 43, 3, 9, 82, 10]

Nível 0 (1 array):     [38, 27, 43, 3, 9, 82, 10]
                       ↓ divide

Nível 1 (2 arrays):    [38, 27, 43]  [3, 9, 82, 10]
                       ↓ divide

Nível 2 (4 arrays):    [38]  [27, 43]  [3, 9]  [82, 10]
                       ↓ divide

Nível 3 (7 arrays):    [38]  [27]  [43]  [3]  [9]  [82]  [10]
                       ↓ merge (O(n) em cada nível)

Nível 2 (sorted):      [27, 38, 43]  [3, 9, 10, 82]
                       ↓ merge

Nível 1 (sorted):      [3, 9, 10, 27, 38, 43, 82]

Total: log₂(7) ≈ 3 níveis × n operações = O(n log n)
```

#### ⚙️ Algoritmos O(n log n):
- **Merge Sort**
- **Quick Sort**
- **Heap Sort**

---

### 5️⃣ **O(n²) - Quadrático**

⚠️ **Loop dentro de loop!**

#### 📊 Gráfico Visual:
```
Tempo
  |                                    •
  |                              •
  |                         •
  |                    •
  |               •
  |          •
  |     •
  |  •
  |______________________________ Input (n)
  
O(n²) = crescimento RÁPIDO!
```

#### 💡 Exemplo: Bubble Sort

```javascript
function bubbleSort(arr) {
  const n = arr.length;
  
  for (let i = 0; i < n; i++) {           // Loop 1: O(n)
    for (let j = 0; j < n - i - 1; j++) { // Loop 2: O(n)
      if (arr[j] > arr[j + 1]) {
        // Trocar
        [arr[j], arr[j + 1]] = [arr[j + 1], arr[j]];
      }
    }
  }
  return arr;
}

// Array com 10 elementos → até 10 × 10 = 100 comparações
// Array com 100 elementos → até 100 × 100 = 10.000 comparações
// Array com 1000 elementos → até 1000 × 1000 = 1.000.000 comparações
```

#### 🎬 Simulação:

```
Array: [5, 3, 8, 2, 1]

Passagem 1:
  Comparação 1: 5 > 3 → Troca → [3, 5, 8, 2, 1]
  Comparação 2: 5 < 8 → Sem troca
  Comparação 3: 8 > 2 → Troca → [3, 5, 2, 8, 1]
  Comparação 4: 8 > 1 → Troca → [3, 5, 2, 1, 8]

Passagem 2:
  Comparação 1: 3 < 5 → Sem troca
  Comparação 2: 5 > 2 → Troca → [3, 2, 5, 1, 8]
  Comparação 3: 5 > 1 → Troca → [3, 2, 1, 5, 8]

... e assim por diante

Pior caso: n × (n-1) ÷ 2 = O(n²)
```

#### 📋 Outros Exemplos O(n²):

```javascript
// Nested loops
function printAllPairs(arr) {
  for (let i = 0; i < arr.length; i++) {      // O(n)
    for (let j = 0; j < arr.length; j++) {    // O(n)
      console.log(arr[i], arr[j]);
    }
  }
}

// Selection Sort
function selectionSort(arr) {
  for (let i = 0; i < arr.length; i++) {           // O(n)
    let minIndex = i;
    for (let j = i + 1; j < arr.length; j++) {    // O(n)
      if (arr[j] < arr[minIndex]) {
        minIndex = j;
      }
    }
    [arr[i], arr[minIndex]] = [arr[minIndex], arr[i]];
  }
  return arr;
}
```

---

## 📊 Comparação de Performance

### Tabela de Operações para Diferentes Tamanhos

| Input Size | O(1) | O(log n) | O(n) | O(n log n) | O(n²) | O(2ⁿ) |
|-----------|------|----------|------|-----------|-------|-------|
| 10 | 1 | 3 | 10 | 33 | 100 | 1.024 |
| 100 | 1 | 7 | 100 | 664 | 10.000 | 1.27×10³⁰ |
| 1.000 | 1 | 10 | 1.000 | 9.965 | 1.000.000 | ∞ |
| 10.000 | 1 | 13 | 10.000 | 132.877 | 100.000.000 | ∞ |
| 100.000 | 1 | 17 | 100.000 | 1.660.963 | 10.000.000.000 | ∞ |

### Visualização Relativa

```
Para 1000 elementos:

O(1)       │█
O(log n)   │███
O(n)       │████████████████████ (1.000)
O(n log n) │████████████ (10.000)
O(n²)      │████████████████████████████████████████ (1.000.000)
O(2ⁿ)      │ (impossível de desenhar!)
```

---

## 🎓 Resumo das Notações

| Notação | Cenário | Aceitável? |
|---------|---------|-----------|
| **O(1)** | Constante | ✅ Excelente |
| **O(log n)** | Logarítmico | ✅ Excelente |
| **O(n)** | Linear | ✅ Bom |
| **O(n log n)** | Linearítmico | ✅ Aceitável |
| **O(n²)** | Quadrático | ⚠️ Pode ser problema |
| **O(n³)** | Cúbico | ⛔ Problema |
| **O(2ⁿ)** | Exponencial | ⛔ Evitar! |
| **O(n!)** | Fatorial | ⛔ NÃO USAR! |

---

## 💡 Regras de Big O

1. **Remover Constantes**: O(2n) = O(n), O(n + 5) = O(n)
2. **Remover Termos Menores**: O(n² + n) = O(n²)
3. **O Termo Dominante Vence**: O(n² + n log n) = O(n²)

### Exemplos:

```javascript
function example1(n) {
  let sum = 0;
  for (let i = 0; i < n; i++) {        // O(n)
    sum += i;
  }
  for (let i = 0; i < n; i++) {        // O(n)
    sum -= i;
  }
  return sum;
}
// Total: O(n) + O(n) = O(2n) = O(n) ← Remove constante!

function example2(n) {
  for (let i = 0; i < n; i++) {        // O(n)
    for (let j = 0; j < n; j++) {      // O(n)
      console.log(i, j);
    }
  }
  for (let i = 0; i < n; i++) {        // O(n)
    console.log(i);
  }
}
// Total: O(n²) + O(n) = O(n²) ← Termo menor removido!
```

---

## 🚀 Conclusão

- **Big O = Escalabilidade**, não performance absoluta
- Sempre considere o **pior cenário**
- Use análise de **tempo** E **espaço**
- Escolha algoritmos com melhor complexidade para grandes inputs
- Nem sempre a solução "mais rápida" é a melhor para escalabilidade!
