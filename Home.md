# Doef-cil - Sistema de Doações

<p align="center">
  <img src="https://github.com/ludmilazm/Doef-cil/blob/main/doefacil.png?raw=true" alt="Logo DoeFácil" width="200"/>
</p>


## 1. Introdução (Home)

Doef-cil é um sistema de doações desenvolvido em Java que facilita o processo de doação de bens entre doadores e instituições. A plataforma permite que os usuários (doadores) façam doações de forma simples, e as instituições são notificadas automaticamente sobre novas doações. A ideia central do sistema é simplificar e automatizar o processo de doações, além de permitir que as instituições acompanhem as doações recebidas de maneira eficaz.

### Motivação
O principal objetivo ao desenvolver o Doef-cil foi criar uma aplicação que simulasse um sistema de doações real, aplicando diversos padrões de projeto para estruturar o código de maneira eficiente e modular. A motivação surgiu da necessidade de aprender e aplicar conceitos de design de software, como o uso de padrões de projeto (Observer, Strategy, Factory, Adapter), que ajudam a resolver problemas recorrentes no desenvolvimento de sistemas orientados a objetos.

Além disso, a ideia foi fornecer uma solução simples e eficaz para o gerenciamento de doações, uma área que sempre precisa de sistemas mais otimizados e fáceis de usar.

---

## 2. Padrões de Projeto

### Observer
Utilizado para notificar as instituições automaticamente quando uma nova doação é registrada. O Observer é utilizado no Doef-cil para notificar as instituições sempre que uma nova doação é registrada, ou seja quando um doador faz uma doação, o sistema notifica todas as instituições cadastradas para que possam processar a doação de forma adequada.

```java
public interface Observer {
    void atualizar(Doacao doacao);
}

public class InstituicaoObserver implements Observer {
    public void atualizar(Doacao doacao) {
        System.out.println("Nova doação recebida: " + doacao.getDescricao());
    }
}
```

### Strategy
O Strategy permite que o critério de ordenação das doações seja alterado dinamicamente. O sistema pode ordenar as doações de acordo com diferentes critérios, como nome ou categoria, sem precisar modificar o código de ordenação diretamente.

```java
public interface OrdenacaoStrategy {
    void ordenar(List<Doacao> doacoes);
}

public class OrdenarPorNome implements OrdenacaoStrategy {
    public void ordenar(List<Doacao> doacoes) {
        doacoes.sort(Comparator.comparing(Doacao::getNome));
    }
}
```

### Adapter
O Adapter foi utilizado para adaptar a classe DoacaoAntiga (legado) para o novo formato de doações. Isso foi feito para garantir compatibilidade entre o sistema novo e versões anteriores sem a necessidade de refatoração completa.

```java
public class DoacaoAdapter extends Doacao {
    private DoacaoAntiga antiga;

    public DoacaoAdapter(DoacaoAntiga antiga) {
        super(antiga.getNome(), antiga.getCategoria());
        this.antiga = antiga;
    }
}
```

### Factory
O Factory foi utilizado para criar instâncias de usuários (doadores ou instituições) sem precisar especificar a classe exata a ser instanciada. Isso permite que o código seja mais flexível e mantenha uma boa organização.

```java
public class UsuarioFactory {
    public static Usuario criarUsuario(String tipo, String nome) {
        if (tipo.equals("doador")) return new Doador(nome);
        else return new Instituicao(nome);
    }
}
```

---

## 3. Princípios de Projeto

### Encapsulamento
Cada classe encapsula seus dados e comportamentos. Nesse sentido, também é importante destacar que com o encapsulamento as classes tendem a ficarem mais acopladas, ou seja limitamos através do acoplamento o acesso a modificações perigosas dentro do código, por isso a utilização dos modificadores de acesso (privado, publico e protegido) são importantes para o bom funcionamento do código. Com isso, a classe abaixo retrata a utilização do encapsulamento ao declarar dois atributos ( nome e categoria) como privados, garantindo assim que qualquer parte do código externo faca alteração nesses campos.

```java
public class Doacao {
    private String nome;
    private String categoria;

    public String getNome() { return nome; }
    public void setNome(String nome) { this.nome = nome; }
}
```

### Aberto/Fechado (Open/Closed Principle)
O sistema foi projetado para ser aberto para extensão e fechado para modificação. Isso significa que, sempre que for necessário adicionar uma nova funcionalidade (como um novo critério de ordenação), podemos estender o sistema sem precisar modificar as classes existentes. Nesse sentido, a principal vantagem de seguir este principio de projeto é a facilidade em adicionar novos requisitos a uma classe já existente sem a necessidade de modifica- lá, evitando assim possíveis bugs.

```java
public interface OrdenacaoStrategy {
    void ordenar(List<Doacao> doacoes);
}
```

### Responsabilidade Única (Single Responsibility Principle)
 Cada classe no Doef-cil foi projetada para ter uma única responsabilidade. Isso facilita a manutenção e a extensão do sistema. Por exemplo, a classe Doacao é responsável apenas por armazenar informações sobre uma doação, enquanto a classe RepositorioDoacoes lida com o armazenamento e a notificação das doações.

```java
public class RepositorioDoacoes {
    private List<Doacao> doacoes;
    public void adicionarDoacao(Doacao d) { doacoes.add(d); }
}
```


### Princípio da Substituição de Liskov (LSP)
Este princípio foi seguido ao garantir que as subclasses (Doador, Instituição) pudessem substituir a classe base Usuário sem alterar o comportamento do sistema. Isso foi feito garantindo que a interface de cada classe derivada fosse compatível com a classe base.



## 4. Framework (Opcional)

*Nenhum framework externo foi utilizado neste projeto.*
 O projeto foi desenvolvido sem o uso de frameworks externos, optando-se por uma implementação mais simples em Java. No entanto, poderia ser interessante aplicar frameworks como Spring no futuro para melhorar a estrutura de controle de dependências e a escalabilidade do sistema.

---

## 5. Conclusão

### Lições Aprendidas
Durante o desenvolvimento do Doef-cil, aprendi muito sobre a importância de usar padrões de projeto em sistemas orientados a objetos. A aplicação desses padrões não só melhorou a estrutura do código, mas também facilitou a manutenção e a extensão futura do sistema. O aprendizado sobre princípios como o SRP e OCP foi fundamental para garantir que o sistema fosse modular e de fácil manutenção.

### Dificuldades Encontradas
A principal dificuldade foi a adaptação do sistema legado para o novo formato, especialmente no que diz respeito à integração entre as classes antigas e as novas, utilizando o padrão Adapter. Outra dificuldade foi implementar o padrão Observer de forma eficiente, garantindo que as notificações fossem enviadas corretamente e no momento certo.


## 6. Autores

- Ludmila Z. M.

