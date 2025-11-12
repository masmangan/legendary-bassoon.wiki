# Relatórios de Testes (Lucas)

## Plano de Testes

### Introdução

Este plano de testes contempla o sistema **OrangeHRM**, focado no fluxo principal de **Login e Logout** do usuário administrador.  
O teste foi implementado em **Python** utilizando a biblioteca **Selenium WebDriver**, com execução automatizada em ambiente de demonstração público.  
O código está localizado na branch `login-logout-tests`, no arquivo `login_logout_test.py`.

- - -

## Como executar

### 1\. Crie um ambiente virtual (opcional, recomendado)

```
python3 -m venv venv
source venv/bin/activate  # Linux/macOS
# .\venv\Scripts\activate  # Windows
```

### 2\. Instale o Selenium

```
pip install selenium
```

### 3\. Execute o teste

```
python login_logout_test.py
```

O navegador abrirá automaticamente e realizará as ações de login e logout no sistema demo do OrangeHRM.

- - -

## Objetivos

A jornada de usuário validada é o **Login e Logout** do sistema OrangeHRM.

### Fluxo testado:

1.  Acessar o site de login do OrangeHRM
2.  Inserir usuário e senha válidos (`Admin` / `admin123`)
3.  Clicar no botão **Login**
4.  Verificar o redirecionamento ao **Dashboard**
5.  Abrir o menu do usuário
6.  Clicar em **Logout**
7.  Verificar retorno à tela inicial de login

- - -

## Casos de Teste

### Login

**Cenário:** Login com credenciais válidas  
**Entradas:** `user = Admin`, `pass = admin123`  
**Passos:** Abrir sistema → Inserir usuário e senha → Clicar em Login  
**Resultado Esperado:** Redirecionar para o Dashboard e exibir mensagem de sucesso  
**Resultado Obtido:** Passou

- - -

### Login Inválido

**Cenário:** Login com credenciais incorretas  
**Entradas:** `user = Admin`, `pass = errado`  
**Passos:** Inserir senha incorreta → Clicar em Login  
**Resultado Esperado:** Exibir mensagem “Invalid credentials”  
**Resultado Obtido:** Passou

- - -

### Logout

**Cenário:** Logout após login bem-sucedido  
**Passos:** Estar logado → Abrir menu do usuário → Clicar em Logout  
**Resultado Esperado:** Retornar à tela inicial de login  
**Resultado Obtido:** Passou

- - -

## Execução dos Testes

**Ambiente de teste:**

*   Sistema Operacional: Windows 11
*   Linguagem: Python 3
*   Navegador: Google Chrome
*   Biblioteca de automação: Selenium WebDriver
*   Método de execução: linha de comando via terminal

- - -

## Resultados dos Testes

| Caso | Resultado | Observação |
| --- | --- | --- |
| Login Válido | Passou | Redirecionou corretamente ao Dashboard |
| Login Inválido | Passou | Mensagem de erro exibida |
| Logout | Passou | Retornou à tela de login corretamente |

- - -

## Conclusão

Os testes confirmam que o fluxo de **Login e Logout** do sistema **OrangeHRM** funciona conforme esperado.  
O sistema autentica corretamente credenciais válidas, rejeita inválidas e redireciona para as páginas corretas.  
Nenhum defeito crítico foi identificado durante os testes.

- - -

## Ferramentas Utilizadas

*   Python 3
*   Selenium WebDriver
*   Google Chrome
*   OrangeHRM Demo ([https://opensource-demo.orangehrmlive.com](https://opensource-demo.orangehrmlive.com))

- - -

## Status

Branch `login-logout-tests` criada, código implementado, Pull Request aberto e relatório publicado na Wiki.