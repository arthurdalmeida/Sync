
# Sync — Thread Synchronization

![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Pthreads](https://img.shields.io/badge/POSIX-Pthreads-6A5ACD?style=flat-square)
![Makefile](https://img.shields.io/badge/Build-Makefile-3776AB?style=flat-square)

Simulação de embarque de passageiros em uma estação de metrô, desenvolvida em C durante a graduação em Ciência da Computação na CESAR School.

O projeto utiliza Pthreads, mutex e variáveis de condição para sincronizar as threads dos passageiros e dos carros, controlando a disponibilidade de assentos e a conclusão do embarque.

<p align="center">
  <img src="images/sync-diagram.svg" alt="Passenger Synchronization" width="90%">
</p>

## Funcionamento

Os passageiros aguardam até que um carro chegue à estação com assentos disponíveis. Cada passageiro reserva um assento e, após o embarque, sinaliza sua conclusão.

O carro só pode sair quando todos os passageiros que reservaram assentos tiverem embarcado e não houver mais assentos livres ou passageiros esperando.

O acesso às variáveis compartilhadas é protegido por um mutex, enquanto as variáveis de condição permitem que as threads aguardem pelos eventos necessários sem utilizar espera ocupada.

### Estruturas de sincronização

| Estrutura | Finalidade |
|---|---|
| `mutex` | Protege o estado compartilhado da estação. |
| `carroChegou` | Sinaliza a disponibilidade de assentos. |
| `todosSentados` | Sinaliza a conclusão do embarque de um passageiro. |

### Funções implementadas

| Função | Descrição |
|---|---|
| `station_init()` | Inicializa a estação e suas estruturas de sincronização. |
| `station_wait_for_car()` | Aguarda a chegada de um carro e reserva um assento. |
| `station_on_board()` | Confirma o embarque do passageiro. |
| `station_load_car()` | Disponibiliza os assentos e aguarda a conclusão do embarque. |

## Estrutura do projeto

```text
Sync/
├── images/
│   └── sync-diagram.svg
├── sync_car.c
├── sync_car.h
├── sync_car-runner.c
├── Makefile
├── evidencias.log
├── aao.pdf
├── .gitignore
└── README.md
```

- `sync_car.c`: implementação da lógica de sincronização.
- `sync_car.h`: definição da estrutura da estação e das funções.
- `sync_car-runner.c`: programa responsável pelos testes de embarque.

## Compilação e execução

É necessário ter um compilador C com suporte a Pthreads e o Make instalado.

```bash
git clone https://github.com/arthurdalmeida/Sync.git
cd Sync
make
```

Execute a simulação:

```bash
./sync_car
```

Para remover o executável:

```bash
make clean
```

## Testes

O programa de testes simula o embarque de 100 passageiros em carros com diferentes quantidades de assentos, verificando situações como:

- Chegada de carros sem passageiros esperando;
- Chegada de carros sem assentos disponíveis;
- Embarque simultâneo de passageiros;
- Controle da quantidade de assentos;
- Saída dos carros somente após a conclusão do embarque;
- Embarque de todos os passageiros.

Quando todos os testes são concluídos corretamente, a mensagem abaixo é exibida:

```text
Looks good!
```

## Conceitos aplicados

- Programação concorrente
- Multithreading
- Exclusão mútua
- Mutex e variáveis de condição
- Regiões críticas
- Sincronização de threads
- Gerenciamento de recursos compartilhados
