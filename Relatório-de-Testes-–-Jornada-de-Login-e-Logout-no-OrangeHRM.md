# Relatórios de Testes (Lucas)

## Plano de Testes

### Introdução
Este plano de testes contempla o sistema **OrangeHRM**, focado no fluxo principal de **Login e Logout** do usuário administrador.  
O teste foi implementado em **Python** utilizando **Selenium WebDriver**, executado no ambiente público do OrangeHRM Demo.  
O código está localizado no diretório `tests/login_logout_test.py`.

---

## Como executar

### 1. Criar ambiente virtual (opcional)
```bash
python3 -m venv venv
source venv/bin/activate  # Linux/macOS
# .\venv\Scripts\activate  # Windows
```

### 2. Instalar dependências
```bash
pip install selenium
```

### 3. Executar o teste
```bash
python tests/login_logout_test.py
```

O navegador abrirá automaticamente e realizará login, validações e logout.

---

## Objetivos
Validar a jornada completa de autenticação, garantindo:
- Login com credenciais válidas  
- Rejeição de credenciais inválidas  
- Acesso ao Dashboard após login  
- Logout funcional  
- Assertivas automáticas para validação do fluxo  

---

## Jornada de Usuário (Fluxo Testado)
1. Acessar a página de login  
2. Inserir usuário e senha válidos  
3. Clicar em **Login**  
4. Validar a exibição do Dashboard (**assert**)  
5. Abrir o menu do usuário  
6. Clicar em **Logout**  
7. Validar retorno à tela de login (**assert**)  
8. Tentar login inválido e validar mensagem de erro (**assert**)  

---

## Casos de Teste

### Login Válido
**Entradas:** `user = Admin`, `pass = admin123`  
**Passos:** Acessar → Inserir credenciais → Logar  
**Assert:** Dashboard exibido corretamente  
**Resultado:** Passou  

---

### Login Inválido
**Entradas:** `user = Admin`, `pass = errado`  
**Passos:** Inserir senha errada → Clicar em Login  
**Assert:** Mensagem “Invalid credentials” exibida  
**Resultado:** Passou  

---

### Logout
**Entradas:** usuário autenticado  
**Passos:** Abrir menu → Clicar em Logout  
**Assert:** Tela de login exibida novamente  
**Resultado:** Passou  

---

## Execução dos Testes
**Ambiente utilizado:**
- Windows 11  
- Python 3  
- Google Chrome / ChromeDriver  
- Selenium WebDriver  
- Execução via terminal  

---

## Resultados dos Testes

| Caso           | Resultado | Observação                                |
|----------------|-----------|--------------------------------------------|
| Login Válido   | Passou    | Dashboard exibido corretamente             |
| Login Inválido | Passou    | Mensagem de erro exibida                   |
| Logout         | Passou    | Tela de login exibida após logout          |

---

## Conclusão
Os testes confirmam que o fluxo de **Login e Logout** do OrangeHRM funciona corretamente.  
As asserts garantem validação automática de cada etapa crítica do processo.  
Nenhum problema crítico foi identificado.

---

## Ferramentas Utilizadas
- Python 3  
- Selenium WebDriver  
- Google Chrome / ChromeDriver  
- OrangeHRM Demo  

---

## Status
Branch `login-logout-tests` criada, testes automatizados com asserts implementados e relatório publicado na Wiki.
