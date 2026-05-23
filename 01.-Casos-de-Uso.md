# Casos de Uso — Sistema de Micromobilidade

<img width="714" height="917" alt="CDU_Micromobilidade_v7-CDU_Micromobilidade drawio" src="https://github.com/user-attachments/assets/3fcf4a0a-0e3d-46d8-897e-373f331d5672" />

---

# Usuário

---

## UC_01 - Localizar Veículos

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; width: 100%;">
  <tr>
    <th style="width: 200px; text-align: left;">Identificação</th>
    <td>UC_01</td>
  </tr>

  <tr>
    <th style="text-align: left;">Descrição Breve</th>
    <td>
      O usuário consulta no mapa a localização e o nível de bateria dos veículos disponíveis.
    </td>
  </tr>

  <tr>
    <th style="text-align: left;">Ator</th>
    <td>Usuário</td>
  </tr>

  <tr>
    <th style="text-align: left; vertical-align: top;">Fluxo Principal</th>
    <td>
      <ul>
        <li>O Usuário acessa o mapa no aplicativo.</li>
        <li>O Sistema consulta todos os veículos com status Disponível.</li>
        <li>O Sistema exibe no mapa a localização e o nível de bateria de cada veículo disponível.</li>
        <li>O Usuário seleciona um veículo para visualizar detalhes.</li>
        <li>O Sistema exibe tipo do veículo, modelo, bateria e tarifa vigente.</li>
      </ul>
    </td>
  </tr>
</table>

### FS001 — Veículos não encontrados

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; width: 100%;">
  <tr>
    <th style="width: 200px; text-align: left;">Identificação</th>
    <td>FS001</td>
  </tr>

  <tr>
    <th style="text-align: left;">Descrição Breve</th>
    <td>
      Não há veículos disponíveis na área visualizada.
    </td>
  </tr>

  <tr>
    <th style="text-align: left; vertical-align: top;">Fluxo Principal</th>
    <td>
      <ul>
        <li>O Sistema não encontra veículos com status Disponível no raio pesquisado.</li>
        <li>O Sistema exibe mensagem sugerindo ampliar o raio de busca.</li>
        <li>O caso de uso é encerrado.</li>
      </ul>
    </td>
  </tr>
</table>

---

## UC_02 - Realizar Reserva / Desbloqueio

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; width: 100%;">
  <tr>
    <th style="width: 200px; text-align: left;">Identificação</th>
    <td>UC_02</td>
  </tr>

  <tr>
    <th style="text-align: left;">Descrição Breve</th>
    <td>
      O usuário reserva um veículo por até 5 minutos ou realiza o desbloqueio imediato.
    </td>
  </tr>

  <tr>
    <th style="text-align: left;">Ator</th>
    <td>Usuário</td>
  </tr>

  <tr>
    <th style="text-align: left; vertical-align: top;">Fluxo Principal</th>
    <td>
      <ul>
        <li>O Usuário seleciona um veículo disponível no mapa.</li>
        <li>O Sistema abre a tela de reserva.</li>
        <li>O Usuário reserva o veículo.</li>
        <li>O Sistema inicia o timer de 5 minutos e gera botão de desbloqueio. [FS001] [FS002]</li>
      </ul>
    </td>
  </tr>
</table>

### FS001 — Timer de 5 minutos expira

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; width: 100%;">
  <tr>
    <th style="width: 200px; text-align: left;">Identificação</th>
    <td>FS001</td>
  </tr>

  <tr>
    <th style="text-align: left;">Descrição Breve</th>
    <td>Timer de 5 minutos expira.</td>
  </tr>

  <tr>
    <th style="text-align: left; vertical-align: top;">Fluxo Principal</th>
    <td>
      <ul>
        <li>O Sistema identifica expiramento do timer de 5 minutos.</li>
        <li>O Sistema cancela a reserva.</li>
        <li>O Sistema libera o veículo para outros clientes.</li>
        <li>O Sistema notifica o cliente sobre a expiração.</li>
      </ul>
    </td>
  </tr>
</table>

### FS002 — Usuário aperta botão de desbloqueio

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; width: 100%;">
  <tr>
    <th style="width: 200px; text-align: left;">Identificação</th>
    <td>FS002</td>
  </tr>

  <tr>
    <th style="text-align: left;">Descrição Breve</th>
    <td>
      O usuário, estando dentro do tempo definido, decide realizar o desbloqueio do veículo.
    </td>
  </tr>

  <tr>
    <th style="text-align: left; vertical-align: top;">Fluxo Principal</th>
    <td>
      <ul>
        <li>O Usuário aperta a opção de desbloquear veículo.</li>
        <li>O Sistema verifica se o tempo está dentro do timer.</li>
        <li>O Sistema altera o status do veículo de Reservado para Desbloqueado.</li>
        <li>O Sistema exibe orientações para leitura do QR Code do veículo.</li>
        <li>O Usuário dirige-se ao veículo e escaneia o QR Code.</li>
        <li>O Sistema valida o QR Code.</li>
        <li>O Sistema desbloqueia o veículo e altera o status para Em Uso.</li>
        <li>O Sistema registra o início da viagem.</li>
      </ul>
    </td>
  </tr>
</table>

### FS003 — Veículo indisponível

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; width: 100%;">
  <tr>
    <th style="width: 200px; text-align: left;">Identificação</th>
    <td>FS003</td>
  </tr>

  <tr>
    <th style="text-align: left;">Descrição Breve</th>
    <td>
      O veículo foi reservado ou desbloqueado por outro usuário anteriormente.
    </td>
  </tr>

  <tr>
    <th style="text-align: left; vertical-align: top;">Fluxo Principal</th>
    <td>
      <ul>
        <li>O Sistema informa que o veículo não está mais disponível.</li>
        <li>O Usuário é redirecionado ao mapa para escolher outro veículo.</li>
      </ul>
    </td>
  </tr>
</table>

---

## UC_03 - Devolver Veículos

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; width: 100%;">
  <tr>
    <th style="width: 200px; text-align: left;">Identificação</th>
    <td>UC_03</td>
  </tr>

  <tr>
    <th style="text-align: left;">Descrição Breve</th>
    <td>
      O usuário encerra a viagem devolvendo o veículo em uma área de estacionamento permitida.
    </td>
  </tr>

  <tr>
    <th style="text-align: left;">Ator</th>
    <td>Usuário</td>
  </tr>

  <tr>
    <th style="text-align: left; vertical-align: top;">Fluxo Principal</th>
    <td>
      <ul>
        <li>O Usuário seleciona Encerrar Viagem no aplicativo.</li>
        <li>O Sistema valida via GPS se o veículo está em uma área permitida. [FS001]</li>
        <li>O Sistema bloqueia o veículo e altera o status para Disponível.</li>
        <li>O Sistema registra o fim da viagem e sua duração total.</li>
        <li>O Sistema aciona UC_05 (Efetuar Pagamento).</li>
      </ul>
    </td>
  </tr>
</table>

### FS001 — Veículo fora da zona permitida

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; width: 100%;">
  <tr>
    <th style="width: 200px; text-align: left;">Identificação</th>
    <td>FS001</td>
  </tr>

  <tr>
    <th style="text-align: left;">Descrição Breve</th>
    <td>
      O GPS indica que o veículo está fora de uma zona de estacionamento permitida.
    </td>
  </tr>

  <tr>
    <th style="text-align: left; vertical-align: top;">Fluxo Principal</th>
    <td>
      <ul>
        <li>O Sistema informa ao usuário que o local não é permitido para encerramento.</li>
        <li>O Sistema não bloqueia o veículo nem finaliza a viagem.</li>
        <li>O Sistema indica a zona permitida mais próxima.</li>
        <li>O Usuário reposiciona o veículo e tenta encerrar novamente.</li>
      </ul>
    </td>
  </tr>
</table>

---

## UC_04 - Programa de Incentivo

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; width: 100%;">
  <tr>
    <th style="width: 200px; text-align: left;">Identificação</th>
    <td>UC_04</td>
  </tr>

  <tr>
    <th style="text-align: left;">Descrição Breve</th>
    <td>
      O sistema concede créditos ao usuário que devolve veículos em estações de alta demanda.
      Estudantes e professores possuem desconto de 20% no valor do minuto rodado.
    </td>
  </tr>

  <tr>
    <th style="text-align: left;">Ator</th>
    <td>Usuário</td>
  </tr>

  <tr>
    <th style="text-align: left; vertical-align: top;">Fluxo Principal</th>
    <td>
      <ul>
        <li>Após a devolução (UC_03), o Sistema verifica se a zona é classificada como estação de alta demanda. [FS001]</li>
        <li>O Sistema confirma que a condição é atendida.</li>
        <li>O Sistema adiciona créditos na carteira do usuário para uso na próxima viagem.</li>
        <li>O Sistema notifica o Usuário sobre os créditos recebidos.</li>
      </ul>
    </td>
  </tr>
</table>

### FS001 — Zona sem incentivo

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; width: 100%;">
  <tr>
    <th style="width: 200px; text-align: left;">Identificação</th>
    <td>FS001</td>
  </tr>

  <tr>
    <th style="text-align: left;">Descrição Breve</th>
    <td>
      A zona de devolução não está classificada como alta demanda.
    </td>
  </tr>

  <tr>
    <th style="text-align: left; vertical-align: top;">Fluxo Principal</th>
    <td>
      <ul>
        <li>O Sistema identifica que a condição não é atendida.</li>
        <li>Nenhum crédito é concedido.</li>
        <li>O caso de uso é encerrado.</li>
      </ul>
    </td>
  </tr>
</table>

---

# Pagamento

---

## UC_05 - Efetuar Pagamento

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; width: 100%;">
  <tr>
    <th style="width: 200px; text-align: left;">Identificação</th>
    <td>UC_05</td>
  </tr>

  <tr>
    <th style="text-align: left;">Descrição Breve</th>
    <td>
      O sistema calcula o valor da corrida com base em taxa fixa de desbloqueio + valor por minuto,
      aplica descontos conforme o pacote e processa o pagamento via gateway externo.
    </td>
  </tr>

  <tr>
    <th style="text-align: left;">Ator</th>
    <td>Pagamento</td>
  </tr>

  <tr>
    <th style="text-align: left; vertical-align: top;">Fluxo Principal</th>
    <td>
      <ul>
        <li>O Usuario seleciona opção de efetuar pagamento.</li>
        <li>O Sistema calcula o valor da corrida.</li>
        <li>O Sistema verifica a quantidade de corridas realizadas pelo usuário e atribui automaticamente um pacote (Bronze, Prata ou Ouro).</li>
            * Para os usuarios com menos de 5 corridas não sera atribuido nenhum pacote, caso o usuario tenha 5-10 corridas ele recebe o pacote bronze, caso tenha 11-15 corridas ele recebe o pacote Prata e caso tenha mais que 16 corridas ele recebe o pacote ouro.
        <li>O Sistema aplica o desconto conforme o pacote.</li>
        <li>Caso o usuário seja categoria Ouro, ele pode escolher entre desconto total na taxa de desbloqueio ou 50% de desconto na minutagem.</li>
        <li>O Sistema aplica desconto acadêmico de 20% no valor por minuto, se aplicável.</li>
        <li>O Sistema exibe o resumo da viagem e o valor total ao Usuário.</li>
        <li>O Usuário confirma pagamento.</li>
        <li>O Sistema valida os dados com o sistema de Pagamento.</li>
        <li>O Pagamento processa a transação e retorna confirmação. [FS001] </li>
        <li>O Sistema emite o recibo ao Usuário.</li>
      </ul>
    </td>
  </tr>
</table>

### FS001 — Pagamento recusado

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; width: 100%;">
  <tr>
    <th style="width: 200px; text-align: left;">Identificação</th>
    <td>FS001</td>
  </tr>

  <tr>
    <th style="text-align: left;">Descrição Breve</th>
    <td>
      O pagamento rejeita a transação.
    </td>
  </tr>

  <tr>
    <th style="text-align: left; vertical-align: top;">Fluxo Principal</th>
    <td>
      <ul>
        <li>O Pagamento retorna erro na transação.</li>
        <li>O Sistema notifica o Usuário e solicita outro meio de pagamento.</li>
        <li>O Usuário informa um novo método.</li>
        <li>O Sistema reenvia ao Pagamento.</li>
      </ul>
    </td>
  </tr>
</table>

---

# Equipe Operacional

---

## UC_06 - Monitora a Frota

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; width: 100%;">
  <tr>
    <th style="width: 200px; text-align: left;">Identificação</th>
    <td>UC_06</td>
  </tr>

  <tr>
    <th style="text-align: left;">Descrição Breve</th>
    <td>
      A equipe operacional monitora a frota em tempo real.
    </td>
  </tr>

  <tr>
    <th style="text-align: left;">Ator</th>
    <td>Equipe Operacional</td>
  </tr>

  <tr>
    <th style="text-align: left; vertical-align: top;">Fluxo Principal</th>
    <td>
      <ul>
        <li>A Equipe Operacional acessa o painel de monitoramento.</li>
        <li>O Sistema exibe o mapa com todos os veículos, seus status e níveis de bateria atualizados em tempo real.</li>
        <li>O Sistema registra a posição GPS de cada veículo em uso a cada minuto.</li>
        <li>O Sistema gera relatórios de utilização por região, faturamento diário e alertas de veículos parados há mais de 24h.</li>
      </ul>
    </td>
  </tr>
</table>

### FS001 — Veículo sem movimentação

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; width: 100%;">
  <tr>
    <th style="width: 200px; text-align: left;">Identificação</th>
    <td>FS001</td>
  </tr>

  <tr>
    <th style="text-align: left;">Descrição Breve</th>
    <td>
      O sistema detecta veículo sem movimentação por mais de 24 horas.
    </td>
  </tr>

  <tr>
    <th style="text-align: left; vertical-align: top;">Fluxo Principal</th>
    <td>
      <ul>
        <li>O Sistema gera alerta automático e destaca o veículo no mapa.</li>
        <li>A Equipe Operacional recebe notificação.</li>
        <li>A Equipe Operacional agenda verificação de campo.</li>
      </ul>
    </td>
  </tr>
</table>

---

## UC_07 - Identifica Veículos (Baixa Bateria, Manutenção)

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; width: 100%;">
  <tr>
    <th style="width: 200px; text-align: left;">Identificação</th>
    <td>UC_07</td>
  </tr>

  <tr>
    <th style="text-align: left;">Descrição Breve</th>
    <td>
      O sistema gera ordens de serviço automáticas para recolhimento de veículos com baixa bateria ou defeito.
    </td>
  </tr>

  <tr>
    <th style="text-align: left;">Ator</th>
    <td>Equipe Operacional</td>
  </tr>

  <tr>
    <th style="text-align: left; vertical-align: top;">Fluxo Principal</th>
    <td>
      <ul>
        <li>O Sistema detecta veículo com bateria abaixo de 10% ou com defeito reportado.</li>
        <li>O Sistema altera o estado do veículo para Bateria Crítica ou Manutenção.</li>
        <li>O Sistema gera automaticamente uma Ordem de Serviço.</li>
        <li>O Sistema notifica a Equipe Operacional.</li>
        <li>A Equipe Operacional aceita a Ordem de Serviço.</li>
        <li>A Equipe Operacional recolhe o veículo e conclui a Ordem de Serviço.</li>
        <li>O Sistema altera o estado do veículo para Recolhido.</li>
      </ul>
    </td>
  </tr>
</table>

### FS001 — Usuário reporta defeito

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; width: 100%;">
  <tr>
    <th style="width: 200px; text-align: left;">Identificação</th>
    <td>FS001</td>
  </tr>

  <tr>
    <th style="text-align: left;">Descrição Breve</th>
    <td>
      Um usuário reporta problema com o veículo durante ou após a viagem.
    </td>
  </tr>

  <tr>
    <th style="text-align: left; vertical-align: top;">Fluxo Principal</th>
    <td>
      <ul>
        <li>O Usuário acessa Reportar Defeito no aplicativo.</li>
        <li>O Usuário descreve o problema e confirma o envio.</li>
        <li>O Sistema registra o defeito e inicia o fluxo principal a partir do passo 2.</li>
      </ul>
    </td>
  </tr>
</table>

---

## UC_08 - Gerencia Zonas de Estacionamento

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; width: 100%;">
  <tr>
    <th style="width: 200px; text-align: left;">Identificação</th>
    <td>UC_08</td>
  </tr>

  <tr>
    <th style="text-align: left;">Descrição Breve</th>
    <td>
      A equipe operacional gerencia zonas de estacionamento e velocidade limitada.
    </td>
  </tr>

  <tr>
    <th style="text-align: left;">Ator</th>
    <td>Equipe Operacional</td>
  </tr>

  <tr>
    <th style="text-align: left; vertical-align: top;">Fluxo Principal</th>
    <td>
      <ul>
        <li>A Equipe Operacional acessa o módulo de gestão de zonas.</li>
        <li>A Equipe Operacional cadastra ou edita uma zona.</li>
        <li>O Sistema valida os dados e salva a zona.</li>
        <li>O Sistema atualiza o mapa com a nova configuração.</li>
        <li>Para zonas de velocidade limitada, o Sistema integra com o firmware do veículo para aplicar limites.</li>
      </ul>
    </td>
  </tr>
</table>

### FS001 — Remover zona

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; width: 100%;">
  <tr>
    <th style="width: 200px; text-align: left;">Identificação</th>
    <td>FS001</td>
  </tr>

  <tr>
    <th style="text-align: left;">Descrição Breve</th>
    <td>
      A equipe operacional remove uma zona existente.
    </td>
  </tr>

  <tr>
    <th style="text-align: left; vertical-align: top;">Fluxo Principal</th>
    <td>
      <ul>
        <li>A Equipe Operacional seleciona a zona e confirma a remoção.</li>
        <li>O Sistema remove a zona e atualiza o mapa.</li>
      </ul>
    </td>
  </tr>
</table>

---

## UC_09 - Cadastrar Veículos

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; width: 100%;">
  <tr>
    <th style="width: 200px; text-align: left;">Identificação</th>
    <td>UC_09</td>
  </tr>

  <tr>
    <th style="text-align: left;">Descrição Breve</th>
    <td>
      A equipe operacional cadastra novos veículos na frota.
    </td>
  </tr>

  <tr>
    <th style="text-align: left;">Ator</th>
    <td>Equipe Operacional</td>
  </tr>

  <tr>
    <th style="text-align: left; vertical-align: top;">Fluxo Principal</th>
    <td>
      <ul>
        <li>A Equipe Operacional acessa o painel e seleciona Cadastrar Veículo.</li>
        <li>A Equipe Operacional informa tipo do veículo, número de série e município de operação.</li>
        <li>O Sistema valida os dados e registra o veículo com status Disponível.</li>
        <li>O Sistema gera o QR Code do veículo.</li>
        <li>A Equipe Operacional define a tarifa vigente.</li>
        <li>A Equipe Operacional acompanha o histórico de viagens do veículo cadastrado.</li>
      </ul>
    </td>
  </tr>
</table>

### FS001 — Dados inválidos

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; width: 100%;">
  <tr>
    <th style="width: 200px; text-align: left;">Identificação</th>
    <td>FS001</td>
  </tr>

  <tr>
    <th style="text-align: left;">Descrição Breve</th>
    <td>
      Os dados informados são inválidos ou incompletos.
    </td>
  </tr>

  <tr>
    <th style="text-align: left; vertical-align: top;">Fluxo Principal</th>
    <td>
      <ul>
        <li>O Sistema exibe mensagem de erro indicando o campo inválido.</li>
        <li>O Sistema exibe alerta informando quais informações precisam ser corrigidas.</li>
        <li>A Equipe Operacional corrige as informações e confirma novamente.</li>
      </ul>
    </td>
  </tr>
</table>