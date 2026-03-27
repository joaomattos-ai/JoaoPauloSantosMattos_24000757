# Avaliação — Engenharia de Software
**Sistema Integrado de Gestão de Farmácia — MVP Definido pelo Estudante**

SEGUNDO COMMIT PORQUE O PRIMEIRO NAO ACHEI !!!!!!!!!!!!!!!!!!!!!!!!!!!!!

Aluno: Joao Paulo dos Santos Mattos 
RA: 24000757
Data: 26/03/2026
obs: tirei os espaçementos de linhas do puml para não me perder no código (fiz os puml juntos)
obs: não consegui gerar imagem, porém, coloquei os diagramas e o diagrama todo!
---

# 1. Definição do MVP
O meu MVP faz todo aquele processo de venda, identificação, cadastro de cliente e até as emissões de NFs, também inclui estoque e registro de vendas a prazo.

- O que está **dentro** do MVP é: 
 1- cadastro do cliente
 2- consulta dos produtos
 3- verificação do estoque
 4- realiza vendas (vendas a vista e vendas a prazo)
 5- emite as NFs
 6- registro de contas a receber
 7- atualiza automaticamente o estoque
 
- O que está **fora** do MVP  
 1- unificação de mais unidades de farmacia
 2- relátorios avançados
 3- Dashboard estratégico

Exemplo de início:  
o foco foi aquele processo de venda quando cliente compra, a base da operação da farmacia, Isso garante um valor eficaz e imediato, reduzindo muito os erros e melhorando de uma forma estratégica o atendimento ao cliente. 

---

# 2. Regras de Negócio (mínimo: 5)

**RN01 — não pode realizar venda de um produto sem estoque**   
**RN02 — todas as vendas devem ter um comprovante gerado automaticamente**  
**RN03 — todas as vendas a prazo devem gerar automaticamente uma "Conta a Receber"**  
**RN04 — após todas as vendas o estoque tem que ser atualizado automaticamente**  
**RN05 — para vendas a prazo os clientes tem que estar cadastrado no sistema**  
**RN06 — todos os produtos tem que ter um preço para serem vendidos**  

---

# 3. Requisitos Funcionais (mínimo: 8)

**RF01 — cadastrar um cliente**  
**RF02 — consulta de produto por nome, código ou fabricante**  
**RF03 — ver a disponibilidade do estoque**  
**RF04 — fazer a venda**   
**RF05 — fazer a NF de venda** 
**RF06 — fazer venda a prazo**  
**RF07 — fazer conta a receber**
**RF08 — atualizar o estoque de forma automatica**  
**RF09 — validar os dados da venda**

---

# 🛡 4. Requisitos Não Funcionais (mínimo: 4)

**RNF01 — sistema precisa ser acessível no navegador**  
**RNF02 — sistema precisa responder em 2 segundos**
**RNF03 — sistema te, que garantir segurança dos dados**  
**RNF04 — sistema tem que possuir controle do acesso por usuario**  

---

# 5. Casos de Uso (mínimo: 10)
@startuml
left to right direction
actor Atendente
actor Cliente
actor Sistema
rectangle "Sistema Farmácia" {
  Atendente -- (Realizar Venda)
  Atendente -- (Consultar Produto)
  Atendente -- (Cadastrar Cliente)
  (Realizar Venda) .> (Consultar Produto) :
  (Realizar Venda) .> (Cadastrar Cliente) :
  (Realizar Venda) .> (Emitir Comprovante) :
  (Realizar Venda) .> (Registrar Conta a Receber) :
  (Realizar Venda) .> (Validar Estoque) :
  (Realizar Venda) .> (Atualizar Estoque) :
  (Registrar Conta a Receber) .> (Definir Vencimento) :
  (Cadastrar Cliente) .> (Validar Dados Cliente) :
}
@enduml

---

# 6. Documentação dos Casos de Uso

## **UC01 — Realizar Venda**
**Ator(es): Atendente**  
**Descrição: O registro de venda para um cliente**  
**Pré-condições: produto cadastrado**  
**Pós-condições: venda ser registrada, o estoque atualizado e a NF emitida**  

### Fluxo Principal
1.  o atendente inicia a venda
2.  o sistema solicita o produto
3.  atendente fala qual é o produto a quantidade
4.  sistema verifica no estoque
5. o sistema calcula o valor todo
6. o atendente faz a confirmação da venda
7. sistema atualiza o estoque
8. o sistema faz a NF

### Fluxos Alternativos / Exceções
- FA01 —  produto nao encontrado (vai mostrar o erro)
- FA02 —  estoque abaixo do solicitado (a venda não vai ser permitida)

### Relacionamentos
- **Include:** Consultar Produto, Validar Estoque, Emitir Comprovante e Atualizar Estoque
- **Extend:** Registra Conta a Receber

puml: 
@startuml
start
:Iniciar venda;
:Consultar produto;
if (Produto existe?) then (Sim)
  if (Tem estoque?) then (Sim)
    :Informar quantidade;
    :Calcular valor;
    if (Venda a prazo?) then (Sim)
      :Registrar conta a receber;
    endif
    :Atualizar estoque;
    :Emitir comprovante;
  else (Não)
    :Exibir erro de estoque;
  endif
else (Não)
  :Produto não encontrado;
endif
stop
@enduml

/////////////////////////

## **UC02 — Consultar Produto*
**Ator(es):Atendente**  
**Descrição: Busca de informações de um produto**  
**Pré-condições: Produto estar cadastrado**  
**Pós-condições: Mostrar os dados do produto**  

### Fluxo Principal
1.  Atendente fala o nome ou o código ou o fabricante do produto
2.  o sistema faz a busca do produto
3.  o sistema exibe os dados do produto

### Fluxos Alternativos / Exceções
- FA01 —  Produto nao encontrado (vai exibir uma mensagem)

puml: 
@startuml
start
:Informar nome/código;
if (Produto encontrado?) then (Sim)
  :Exibir dados do produto;
else (Não)
  :Exibir erro;
endif
stop
@enduml

/////////////////////////

## **UC03 — Cadastro do Cliente**
**Ator(es):Atendente**  
**Descrição: Cadastro do cliente**  
**Pré-condições: Cliente ter os dados dele em mãos(mas não é mt relacionado ao sistema)**  
**Pós-condições: Cliente registrado no sistema**

### Fluxo Principal
1.  Atendente coloca os dados do cliente
2.  sistema vai validar as informações
3.  sistema vai salvar o cliente

### Fluxos Alternativos / Exceções
- FA01 —  Dados serem invalidos (vai solicitar a correção)

### Relacionamentos
- **Include:** Validar dados cliente

puml:
@startuml
start
:Inserir dados;
if (Dados válidos?) then (Sim)
  :Salvar cliente;
else (Não)
  :Exibir erro;
endif
stop
@enduml

/////////////////////////

## **UC04 — Emitir Comprovante**
**Ator(es):Sistema**  
**Descrição: gerando comprovante da venda**  
**Pré-condições: Venda ser concluida**  
**Pós-condições: comprovante estar disponivel**  

### Fluxo Principal
1.  o sistema gera o comprovante
2.  vai mostrar ou imprimir

### Fluxos Alternativos / Exceções
- FA01 —  Acontecer falha na geração (vai exibir o erro)

puml:
@startuml
start
:Gerar comprovante;
:Exibir ou imprimir;
stop
@enduml

/////////////////////////

## **UC05 — Registra a conta a receber**
**Ator(es):Sistema**  
**Descrição: registra os valores da venda a prazo**  
**Pré-condições: venda a prazo feita**  
**Pós-condições: conta registrada**  

### Fluxo Principal
1.  O sistema cria a conta
2.  o sistema define o vencimento
3.  sistema salva o registro

### Fluxos Alternativos / Exceções
- FA01 —  falha no registro (vai exibir o erro)

### Relacionamentos
- **Include:** Define o vencimento

puml:
@startuml
start
:Criar conta a receber;
:Definir vencimento;
:Salvar registro;
stop
@enduml

/////////////////////////

## **UC06 — validar o estoque*
**Ator(es): Sistema**  
**Descrição: vai verificar a disponibilidade do produto no estoque**  
**Pré-condições: produto ser informado**  
**Pós-condições: estoque retornado**  

### Fluxo Principal
1.  sistema vai consultar o estoque
2.  sistema vai verificar a quantidade
3.  sistema vai voltar o status

### Fluxos Alternativos / Exceções
- FA01 —  Produto não existir (vai exibir o erro)

puml:
@startuml
start
:Consultar quantidade;
if (Quantidade suficiente?) then (Sim)
  :Retornar OK;
else (Não)
  :Retornar erro;
endif
stop
@enduml


/////////////////////////

## **UC07 — Atualizar estoque**
**Ator(es): Sistema**  
**Descrição: atualiza a quantidade de produtos após a venda**  
**Pré-condições: uma venda ser realizada**  
**Pós-condições: estoque atulizado**  

### Fluxo Principal
1.  Sistema vai diminuir a quantidade 
2.  o sistema vai salvar a atualização 

### Fluxos Alternativos / Exceções
- FA01 —  Erro no banco de dados (vai cancelar a operação)

@startuml
start
:Subtrair quantidade;
:Atualizar banco de dados;
stop
@enduml

/////////////////////////

## **UC08 — Validar os dados do cliente
**Ator(es): Sistema**  
**Descrição: valida todos os dados informados na hora do cadastro**  
**Pré-condições: Dados serem registrados**  
**Pós-condições: Dados validados**  

### Fluxo Principal
1.  Sistema vai verificar os campos
2.  sistema vai validar o formato
3.  Sistema vai retornar o resultado

### Fluxos Alternativos / Exceções
- FA01 —  dados não completos (vai exibir erro)
- FA02 —  formato ser inválido (vai exibir erro)

puml:
@startuml
start
:Verificar campos obrigatórios;
if (Dados completos?) then (Sim)
  :Retornar válido;
else (Não)
  :Retornar erro;
endif
stop
@enduml

/////////////////////////

## **UC09 — Define o vencimento**
**Ator(es):Sistema**  
**Descrição:define a data do vencimento para contas a receber**  
**Pré-condições:conta ser criada**  
**Pós-condições: vencimento ficar definido**  

### Fluxo Principal
1.  sistema receber a data de base
2.  sistema calcular o prazo
3.  sistema definir o vencimento

### Fluxos Alternativos / Exceções
- FA01 —  Data ser invalida (vai exibir erro)

puml:
@startuml
start
:Receber data base;
:Calcular prazo;
:Definir vencimento;
stop
@enduml

/////////////////////////

## **UC10 — validar a venda**
**Ator(es): Sistema**  
**Descrição: Validar os dados da venda antes de finalizar**  
**Pré-condições: os dados estar preenchidos**  
**Pós-condições: venda ser validade ou bloqueada**  

### Fluxo Principal
1.  sistema verificar os dados
2.  sistema validar as informações
3.  sistema autorizar as vendas

### Fluxos Alternativos / Exceções
- FA01 —  dados invalidos (bloqueia a venda)
- FA02 —  cliente invalido (vai exibir erro)

puml:
@startuml
start
:Verificar dados da venda;
if (Dados corretos?) then (Sim)
  :Autorizar venda;
else (Não)
  :Bloquear venda;
endif
stop
@enduml

/////////////////////////

DIAGRAMA TODO: 
@startuml
start
:Cliente solicita produto;
:Atendente inicia atendimento;
:Consultar produto;
if (Produto existe?) then (Sim)
  :Verificar estoque;
  if (Tem estoque?) then (Sim)
    :Informar quantidade;
    :Calcular valor;
    if (Cliente cadastrado?) then (Sim)
    else (Não)
      :Cadastrar cliente;
    endif
    if (Pagamento à vista?) then (Sim)
      :Finalizar venda;
    else (Não)
      :Registrar conta a receber;
      :Definir vencimento;
    endif
    :Atualizar estoque;
    :Emitir comprovante;
  else (Não)
    :Exibir erro de estoque;
  endif
else (Não)
  :Produto não encontrado;
endif
:Encerrar atendimento;
stop
@enduml
