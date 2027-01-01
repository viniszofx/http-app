# HTTP Testing App

Aplicativo mobile para testar conexões HTTP e controlar estados de energia (power) de dispositivos na rede local.

## Stack

- React Native + Expo 53 (Expo Router)
- TypeScript
- Jest (jest-expo)

## Telas

### Boas-vindas

![Welcome Screen](./assets/welcome.png)

### Serviço HTTP

![HTTP Service](./assets/http-service.png)

- Campo de IP e porta do dispositivo
- Seleção de método HTTP (GET, POST, PUT, DELETE)
- Botões de testar conexão e enviar requisição
- Modo de desenvolvimento (development mode)

### Controle de energia

![Power Control](./assets/power-control.png)

- Botões de estado ON/OFF enviados ao dispositivo

## Como rodar

Pré-requisitos: Node.js 18+ e pnpm.

```bash
pnpm install
pnpm start        # Expo — abra no celular com o Expo Go ou em emulador
pnpm android      # Android
pnpm ios          # iOS
pnpm web          # Web
```

## Estrutura

```
├── app/           # Rotas (Expo Router): index e httpservice/
├── components/    # Componentes de interface
├── constants/     # Constantes do app
└── assets/        # Imagens e capturas
```

## Autor

Osiris Vinicius Mendes de Souza — desenvolvedor full stack.
[viniccius.com.br](https://www.viniccius.com.br) · [LinkedIn](https://www.linkedin.com/in/viniszofx/) · [GitHub](https://github.com/viniszofx)
