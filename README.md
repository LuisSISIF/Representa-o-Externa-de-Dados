# Representação Externa de Dados em Java

## Objetivo

Este trabalho tem como objetivo implementar mecanismos de serialização e desserialização de objetos Java utilizando diferentes formatos de representação externa de dados:

- Protocol Buffers (Protobuf)
- Apache Avro
- MessagePack

Foram utilizadas as classes POJO `Person` e `Address` como base para todos os testes realizados.

---

# Estrutura do Projeto

```text
src
│
├── pojos
│   ├── Person.java
│   └── Address.java
│
├── messagepack
│   ├── MessagePackWriter.java
│   ├── MessagePackReader.java
│   └── MessagePackMain.java
│
├── avro
│   ├── AvroWriter.java
│   ├── AvroReader.java
│   └── AvroMain.java
│
├── protobuf
│   ├── PersonOuterClass.java
│   ├── ProtobufWriter.java
│   ├── ProtobufReader.java
│   └── ProtobufMain.java
│
├── person.avsc
└── person.proto
```

---

# Bibliotecas Utilizadas

- avro-1.12.1.jar
- protobuf-java-4.35.1.jar
- jackson-annotations-2.17.2.jar
- jackson-core-2.17.2.jar
- jackson-databind-2.17.2.jar
- jackson-dataformat-msgpack-0.9.8.jar
- msgpack-core-0.9.8.jar
- slf4j-api-2.0.13.jar
- slf4j-simple-2.0.13.jar

---

# Implementação

## MessagePack

O MessagePack é um formato binário eficiente semelhante ao JSON, porém mais compacto.

### Arquivos Implementados

- MessagePackWriter.java
- MessagePackReader.java
- MessagePackMain.java

### Funcionamento

1. Criação do objeto `Person`.
2. Serialização para o arquivo `person.msgpack`.
3. Desserialização do arquivo.
4. Impressão dos dados recuperados.

### Arquivo Gerado

```text
person.msgpack
```

---

## Apache Avro

O Apache Avro é um sistema de serialização baseado em schemas amplamente utilizado em aplicações de Big Data.

### Arquivos Implementados

- AvroWriter.java
- AvroReader.java
- AvroMain.java

### Arquivos Auxiliares

```text
person.avsc
```

### Funcionamento

1. Leitura do schema Avro.
2. Criação do objeto Person.
3. Serialização para o arquivo `person.avro`.
4. Desserialização do arquivo.
5. Impressão dos dados recuperados.

### Arquivo Gerado

```text
person.avro
```

---

## Protocol Buffers (Protobuf)

Protocol Buffers é uma tecnologia desenvolvida pelo Google para serialização eficiente de dados.

### Arquivos Implementados

- ProtobufWriter.java
- ProtobufReader.java
- ProtobufMain.java

### Arquivos Auxiliares

```text
person.proto
PersonOuterClass.java
```

### Funcionamento

1. Definição do schema no arquivo `.proto`.
2. Geração automática da classe Java utilizando `protoc`.
3. Criação do objeto Person.
4. Serialização para o arquivo `person.pb`.
5. Desserialização do arquivo.
6. Impressão dos dados recuperados.

### Arquivo Gerado

```text
person.pb
```

---

# Como Executar

Execute as classes Main de cada tecnologia:

## MessagePack

```java
MessagePackMain
```

## Apache Avro

```java
AvroMain
```

## Protocol Buffers

```java
ProtobufMain
```

Cada execução realiza:

1. Criação do objeto Person;
2. Serialização em arquivo;
3. Desserialização do arquivo;
4. Impressão dos dados recuperados.

---

# Resultados Obtidos

Foram gerados os seguintes arquivos:

```text
person.msgpack
person.avro
person.pb
```

Todos os formatos foram capazes de serializar e desserializar corretamente os objetos utilizados nos testes.

---

# Análise Comparativa

## Quais vantagens e desvantagens cada tecnologia apresenta?

### Protocol Buffers

#### Vantagens

- Arquivos extremamente compactos.
- Alta velocidade de serialização e desserialização.
- Excelente desempenho em comunicação de rede.
- Amplamente utilizado em sistemas distribuídos modernos.

#### Desvantagens

- Necessidade de definir schemas `.proto`.
- Exige geração automática de código.

### Apache Avro

#### Vantagens

- Excelente integração com ecossistemas Big Data.
- Permite evolução de schemas.
- Amplamente utilizado com Kafka, Hadoop e Spark.

#### Desvantagens

- Implementação mais complexa.
- Arquivos geralmente maiores que os gerados pelo Protobuf.

### MessagePack

#### Vantagens

- Implementação simples.
- Fácil integração com aplicações Java.
- Arquivos compactos.

#### Desvantagens

- Menor adoção em grandes sistemas distribuídos.
- Menor suporte a schemas quando comparado ao Avro e Protobuf.

---

## Em quais tipos de sistemas cada formato costuma ser utilizado?

### Protocol Buffers

- Microsserviços
- gRPC
- Sistemas distribuídos
- Comunicação entre servidores

### Apache Avro

- Apache Kafka
- Apache Hadoop
- Apache Spark
- Sistemas de Big Data

### MessagePack

- APIs REST
- Aplicações Web
- Comunicação entre aplicações

---

## Qual formato gerou o menor arquivo?

Durante os testes realizados, o Protocol Buffers apresentou o menor tamanho de arquivo, seguido pelo MessagePack e pelo Apache Avro.

---

## Qual formato foi mais simples de implementar?

O MessagePack foi o formato mais simples de implementar, pois utilizou serialização direta através da biblioteca Jackson, sem necessidade de definição de schemas ou geração automática de código.

---

## Qual formato parece mais adequado para Sistemas Distribuídos modernos?

O Protocol Buffers mostrou-se o formato mais adequado para sistemas distribuídos modernos devido ao seu alto desempenho, tamanho reduzido dos arquivos, baixo consumo de banda e ampla utilização em arquiteturas de microsserviços e comunicação via gRPC.

---

# Conclusão

A implementação permitiu comparar três importantes tecnologias de serialização utilizadas atualmente. Todas atenderam ao objetivo proposto, porém cada uma apresenta características específicas para diferentes cenários.

O MessagePack destacou-se pela simplicidade de implementação, o Apache Avro pela integração com plataformas de Big Data e o Protocol Buffers pelo desempenho e eficiência em sistemas distribuídos modernos.
