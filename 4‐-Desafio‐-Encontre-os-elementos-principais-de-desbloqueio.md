

# Fluxo de Verificação do Padrão de Desbloqueio (Adriano Mourão)

Este documento detalha como o padrão de desbloqueio desenhado pelo usuário é verificado no sistema, com base no arquivo `KeyguardPatternViewController.java`.

A verificação não é uma única linha de código `if (padrao == salvo)`, mas sim um processo assíncrono e seguro, dividido em quatro etapas principais.

## 1\. Detecção: O Padrão é Concluído

Tudo começa quando o usuário termina de desenhar o padrão e levanta o dedo. A classe controladora (`KeyguardPatternViewController`) escuta esse evento através de uma classe interna chamada `UnlockPatternListener`.

O método-chave que inicia tudo é o `onPatternDetected`:

**Arquivo:** `KeyguardPatternViewController.java`
**Método:** `onPatternDetected(List<LockPatternView.Cell> pattern)`

```java
    private class UnlockPatternListener implements LockPatternView.OnPatternListener {
        
        // ... (outros métodos como onPatternStart)

        @Override
        public void onPatternDetected(final List<LockPatternView.Cell> pattern) {
            // O usuário acabou de desenhar. O padrão está na variável 'pattern'.
            // O processo de verificação começa aqui.
            mKeyguardUpdateMonitor.setCredentialAttempted();
            mLockPatternView.disableInput();

            // ... (Lógica para verificar se o padrão não é muito curto)

            // Inicia a verificação assíncrona (veja a próxima etapa)
            mPendingLockCheck = LockPatternChecker.checkCredential(
                    mLockPatternUtils,
                    LockscreenCredential.createPattern(pattern),
                    userId,
                    new LockPatternChecker.OnCheckCallback() {
                         // ... (O callback de resultado é definido aqui)
                    });
        }
    }
```

## 2\. Delegação: Enviando o Padrão para Verificação

Por razões de segurança, o `KeyguardPatternViewController` **não** compara o padrão diretamente. Ele não tem acesso ao padrão salvo pelo usuário.

Em vez disso, ele "delega" a tarefa a um serviço seguro do sistema Android, o `LockPatternChecker`. A linha principal é esta:

```java
mPendingLockCheck = LockPatternChecker.checkCredential(
        mLockPatternUtils,
        LockscreenCredential.createPattern(pattern), // O padrão que o usuário desenhou
        userId,                                    // O ID do usuário atual
        new LockPatternChecker.OnCheckCallback() { ... } // O objeto que receberá a RESPOSTA
);
```

O controlador envia o padrão desenhado e, o mais importante, fornece um "callback" — um objeto que o sistema usará para enviar a resposta (seja "correto" ou "incorreto") quando a verificação terminar.

## 3\. Callback: Recebendo a Resposta

Como a verificação é assíncrona (ocorre em segundo plano), a resposta chega nos métodos dentro do `OnCheckCallback` que foi definido na etapa anterior.

Existem dois métodos principais de resposta:

  * `onEarlyMatched()`: Chamado se o sistema detectar uma correspondência muito rapidamente (uma otimização).
  * `onChecked(boolean matched, int timeoutMs)`: Este é o callback principal. Ele é chamado quando a verificação está completa.

<!-- end list -->

```java
            new LockPatternChecker.OnCheckCallback() {
                
                // ...

                @Override
                public void onChecked(boolean matched, int timeoutMs) {
                    mLatencyTracker.onActionEnd(ACTION_CHECK_CREDENTIAL_UNLOCKED);
                    mLockPatternView.enableInput();
                    mPendingLockCheck = null;
                    
                    // AQUI ESTÁ A RESPOSTA!
                    // A variável 'matched' será 'true' se o padrão estiver correto
                    // e 'false' se estiver incorreto.
                    
                    if (!matched) {
                        // Se 'matched' for falso, chama a lógica de falha
                        onPatternChecked(userId, false /* matched */, timeoutMs,
                                true /* isValidPattern */);
                    }
                    // Se 'matched' for verdadeiro, o método onEarlyMatched()
                    // geralmente já tratou disso.
                }

                // ...
            });
```

## 4\. Decisão: A Lógica "If (Correto) / Else (Incorreto)"

A resposta `boolean matched` (seja de `onChecked` ou `onEarlyMatched`) é finalmente passada para o método que toma a decisão final: `onPatternChecked`.

**Este é o local que contém a lógica "if/else" que você procura.**

**Arquivo:** `KeyguardPatternViewController.java`
**Método:** `onPatternChecked(int userId, boolean matched, int timeoutMs, boolean isValidPattern)`

```java
    private void onPatternChecked(int userId, boolean matched, int timeoutMs,
            boolean isValidPattern) {
        
        // ...
        
        if (matched) {
            //
            // SUCESSO: O padrão está CORRETO
            //
            mBouncerHapticPlayer.playAuthenticationFeedback(true); // Toca vibração de sucesso
            getKeyguardSecurityCallback().reportUnlockAttempt(userId, true, 0); // Reporta sucesso
            
            if (dismissKeyguard) {
                mLockPatternView.setDisplayMode(LockPatternView.DisplayMode.Correct); // Mostra verde
                // A linha mais importante: DISPENSA a tela de bloqueio
                getKeyguardSecurityCallback().dismiss(true, userId, SecurityMode.Pattern);
            }

        } else {
            //
            // FALHA: O padrão está INCORRETO
            //
            mBouncerHapticPlayer.playAuthenticationFeedback(false); // Toca vibração de falha
            mLockPatternView.setDisplayMode(LockPatternView.DisplayMode.Wrong); // Mostra vermelho
            
            if (isValidPattern) {
                getKeyguardSecurityCallback().reportUnlockAttempt(userId, false, timeoutMs);
                if (timeoutMs > 0) {
                    // Muitas tentativas erradas: Inicia o timer de bloqueio
                    handleAttemptLockout(deadline);
                }
            }
            if (timeoutMs == 0) {
                // Tentativa errada normal: Mostra msg de erro e limpa o padrão
                mMessageAreaController.setMessage(R.string.kg_wrong_pattern);
                mLockPatternView.postDelayed(mCancelPatternRunnable, PATTERN_CLEAR_TIMEOUT_MS);
            }
        }
    }
```

-----

### Resumo da Verificação
>
> 1.  **`UnlockPatternListener.onPatternDetected`**: Detecta o padrão desenhado.
> 2.  **`LockPatternChecker.checkCredential`**: Envia o padrão para um verificador seguro do sistema.
> 3.  **`OnCheckCallback.onChecked`**: Recebe a resposta assíncrona (`true` ou `false`).
> 4.  **`onPatternChecked`**: Contém o `if (matched)` que executa a lógica de **desbloquear** (`.dismiss()`) ou **mostrar erro** (`.setDisplayMode(Wrong)`).

-----

### Processo para encontrar o código
> 1.  **`Busca`**: Fui utilizad IA para encontrar o nome do arquivo no AOSP
> 2.  **`Busca`**: Ao encontrar o nome do arquivo, foi realizada a busca do mesmo no cs.android.com
> 3.  **`Busca`**: Por fim foi utilizada IA para inspecionar o código e encontrar o que foi solicitado, conforme descrito acima.

