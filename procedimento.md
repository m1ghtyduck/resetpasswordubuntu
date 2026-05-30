# Reset de Senha Root — Ubuntu / Debian via GRUB

> **Pré-requisito:** acesso físico à máquina.  
> Funciona em Ubuntu e Debian com GRUB padrão.

---

## Quando usar

Máquinas cujo usuário/senha foram perdidos (ex: ex-funcionários) e você precisa recuperar o acesso sem reinstalar o sistema.

---

## Passo a passo

### 1. Abrir o menu do GRUB

Reinicie a máquina e segure:
- **`Shift`** → BIOS legado
- **`Esc`** → UEFI

### 2. Editar a entrada de boot

No menu do GRUB, selecione a primeira opção e pressione **`e`** para editar.

### 3. Localizar a linha do kernel

Procure a linha que começa com:
```
linux /boot/vmlinuz-...
```

Vá até o final dessa linha.

### 4. Substituir os parâmetros de boot

Substitua `ro quiet splash` (pode ter variações como `ro quiet splash $vt_handoff`) por:
```
rw init=/bin/bash
```

> Isso monta o sistema em modo leitura/escrita e inicia direto em um shell bash como root, pulando o login.

### 5. Dar boot

Pressione **`Ctrl + X`** ou **`F10`** para iniciar com as novas configurações.

### 6. (Se necessário) Remontar o sistema de arquivos

Caso o sistema tenha montado como somente leitura:
```bash
mount -n -o remount,rw /
```

### 7. Redefinir a senha

**Senha do root:**
```bash
passwd root
```

**Senha de um usuário específico:**
```bash
passwd nome_do_usuario
```

Para listar os usuários com home directory:
```bash
cat /etc/passwd | grep /home
```

### 8. Reiniciar

```bash
sync
exec /sbin/init
```

Se o comando acima travar, force o reboot:
```bash
reboot -f
```

---

## Observações

| Situação | O que fazer |
|---|---|
| Ubuntu 20.04+ | A linha pode ter `$vt_handoff` no final — substitua tudo por `rw init=/bin/bash` |
| Secure Boot ativo (UEFI) | Desative o Secure Boot na BIOS antes de tentar |
| Disco criptografado (LUKS) | Este método **não funciona** sem a chave de criptografia |

---

## Pós-acesso (boas práticas)

- Crie um novo usuário administrador para uso regular
- Evite deixar login de root habilitado diretamente
- Documente as credenciais em um gerenciador de senhas corporativo (ex: Bitwarden, 1Password)
