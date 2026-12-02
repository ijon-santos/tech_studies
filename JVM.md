# 1. O que é a JVM

A **JVM (Java Virtual Machine)** é uma **máquina virtual responsável por executar bytecode [[Java]]**.

Ela funciona como uma **camada de abstração entre o programa Java e o sistema operacional**.

Arquitetura simplificada:

Programa Java (.java)  
        ↓  
Compilador  
        ↓  
Bytecode (.class)  
        ↓  
JVM  
        ↓  
Sistema Operacional / Hardware

Essa arquitetura implementa o princípio:

Write Once, Run Anywhere

Ou seja, o mesmo bytecode roda em:

- Windows
    
- Linux
    
- macOS
    
- servidores
    
- dispositivos embarcados
    

---

# 2. Componentes principais da JVM

A JVM é composta por **três subsistemas fundamentais**:

1. Class Loader Subsystem  
2. Runtime Data Areas  
3. Execution Engine

---

# 3. Class Loader Subsystem

O **Class Loader** é responsável por **carregar classes na memória**.

Ele executa três etapas fundamentais.

## 3.1 Loading (Carregamento)

Carrega o arquivo `.class` para memória.

Exemplo:

MinhaClasse.class

É transformado em uma estrutura interna da JVM.

---

## 3.2 Linking

Processo dividido em três partes.

### Verification

Verifica se o bytecode é seguro:

- valida tipos
    
- evita corrupção de memória
    
- impede código malicioso
    

Isso é um grande diferencial de segurança do Java.

---

### Preparation

Aloca memória para variáveis **static**.

Valores padrão são atribuídos.

---

### Resolution

Resolve referências simbólicas.

Exemplo:

System.out.println

É resolvido para endereço real de memória.

---

## 3.3 Initialization

Executa:

static {}

blocos estáticos e inicialização de variáveis static.

---

# 4. Runtime Data Areas (Memória da JVM)

A JVM possui várias áreas de memória.

Arquitetura simplificada:

Thread  
 ├─ PC Register  
 ├─ JVM Stack  
 └─ Native Method Stack  
  
Shared  
 ├─ Heap  
 └─ Method Area

---

# 5. Heap (Área mais importante)

A **Heap** é onde ficam os objetos.

Exemplo:

new Pessoa()  
new String()  
new ArrayList()

Tudo é armazenado na Heap.

Ela é gerenciada pelo **Garbage Collector**.

---

## Estrutura moderna da Heap

Heap  
 ├─ Young Generation  
 │   ├─ Eden  
 │   ├─ Survivor 0  
 │   └─ Survivor 1  
 │  
 └─ Old Generation

---

### Young Generation

Objetos recém criados.

A maioria dos objetos morre aqui.

---

### Old Generation

Objetos que sobrevivem por muito tempo.

---

# 6. Method Area

Armazena:

- metadata de classes
    
- métodos
    
- constantes
    
- bytecode
    

Nas JVM modernas essa área é chamada de **Metaspace**.

---

# 7. JVM Stack

Cada **thread** possui sua própria stack.

Contém:

Stack Frames

Cada método executado cria um frame.

Frame contém:

Local variables  
Operand stack  
Reference to runtime constant pool

---

# 8. PC Register

Cada thread possui um **Program Counter**.

Ele indica:

qual instrução bytecode está sendo executada

---

# 9. Native Method Stack

Usado quando Java chama código nativo.

Exemplo:

C/C++ via JNI.

Relacionado à tecnologia:

Java Native Interface

---

# 10. Execution Engine

O **Execution Engine** executa o bytecode.

Possui três componentes.

---

## 10.1 Interpreter

Executa bytecode **linha por linha**.

Vantagens:

- simples
    
- rápido para iniciar
    

Desvantagem:

- lento para loops intensos.
    

---

## 10.2 JIT Compiler

O **Just-In-Time Compiler** compila bytecode em **código nativo da CPU**.

Isso aumenta drasticamente a performance.

Fluxo:

Bytecode  
   ↓  
JIT  
   ↓  
Código nativo  
   ↓  
CPU

---

## 10.3 Garbage Collector

Responsável por liberar memória automaticamente.

Ele remove objetos que não possuem mais referência.

Exemplo:

Pessoa p = new Pessoa();  
p = null;

O objeto torna-se elegível para coleta.

---

# 11. Algoritmos de Garbage Collection

Alguns algoritmos usados:

### Mark and Sweep

1. marca objetos vivos  
2. remove os mortos

---

### Mark and Compact

Compacta memória após remoção.

Evita fragmentação.

---

### Generational GC

Baseado na hipótese:

a maioria dos objetos morre jovem

Por isso existem:

- Young GC
    
- Full GC
    

---

# 12. Compilação dinâmica e otimizações

O JIT executa otimizações avançadas.

Exemplos:

### Inlining

Substitui chamada de método pelo código direto.

---

### Loop Unrolling

Desenrola loops para acelerar execução.

---

### Escape Analysis

Detecta se objetos podem ficar na stack em vez da heap.

---

# 13. JVM e portabilidade

A JVM transforma Java em linguagem **portável**.

Outras linguagens também rodam nela:

- Kotlin
    
- Scala
    
- Groovy
    

Todas compilam para **bytecode JVM**.

---

# 14. Principais implementações de JVM

A mais usada é:

HotSpot JVM

Outras incluem:

- OpenJ9
    
- GraalVM
    

Exemplo avançado:

GraalVM

---

# 15. Por que a JVM é considerada uma obra-prima de engenharia

Porque combina:

- máquina virtual
    
- compilador dinâmico
    
- sistema de memória
    
- segurança de bytecode
    
- coleta automática de lixo
    
- portabilidade total
    

Poucas tecnologias têm essa sofisticação.

---

# 16. Fluxo completo de execução Java

Código Java (.java)  
       ↓  
javac  
       ↓  
Bytecode (.class)  
       ↓  
Class Loader  
       ↓  
Runtime Data Areas  
       ↓  
Execution Engine  
       ↓  
JIT  
       ↓  
Código nativo  
       ↓  
CPU

---

✅ **Resumo de especialista**

A JVM é simultaneamente:

- uma **máquina virtual**
    
- um **runtime gerenciado**
    
- um **compilador dinâmico**
    
- um **gerenciador automático de memória**
    

Ela é a razão pela qual o ecossistema Java domina:

- bancos
    
- grandes sistemas corporativos
    
- sistemas distribuídos
    
- big data.