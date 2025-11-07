Welcome to the Hands-On-AOSP wiki!

Conclui-se que a string ¨Enter your pattern¨ e controlado pelo identificador¨car_keyguard_enter_your_pattern¨ com o seguinte path:packages/apps/Car/SystemUI/res/values-pt/string.xml e que o seu equivalente em portugues e 


# 1.2 Encontre o codigo fonte da tela de configurações de desbloqueio (@nbo2001)

A string `Choose a screen lock` fica no arquivo `packages/apps/Settings/res/values/strings.xml` com o nome `lock_settings_picker_new_lock_title`, para encontrar apenas digitei a string no campo de busca.

Um dos aquivos que usam é o `packages/apps/Settings/src/com/android/settings/password/SetupChooseLockGeneric.java` no trecho:

```java
            public void onViewCreated(@NotNull View view, Bundle savedInstanceState) {
                super.onViewCreated(view, savedInstanceState);
                GlifPreferenceLayout layout = (GlifPreferenceLayout) view;
                int titleResource = R.string.lock_settings_picker_new_lock_title;

                layout.setHeaderText(titleResource);
                setDivider(new ColorDrawable(Color.TRANSPARENT));
                setDividerHeight(0);
                getHeaderView().setVisible(false);
            }
```

# 2. Encontre o código fonte que controla a tela de configurações do desbloqueio por padrão (@nbo2001)

O metódo resposável por levar o usuário para a tela escolhida é o `onPreferenceTreeClick` presente no arquivo `packages/apps/Settings/src/com/android/settings/password/ChooseLockGeneric.java`, esse método depois de fazer algumas verificações chama o método `setUnlockMethod` com a opção escolhida pelo usuário, que chama o método `updateUnlockMethodAndFinish` -> `getIntentForUnlockMethod(quality)` que chama a `intent` de acordo com o que foi escolhido pelo usuário.

Para encontrar primeiro procurei por `">Set a pattern<"` -> `"lockpassword_choose_your_pattern_header"`

Encontrei o arquivo `packages/apps/Settings/src/com/android/settings/password/SetupChooseLockPattern.java`, continue procurando por ` SetupChooseLockPattern` -> `getLockPatternIntent()` -> `getIntentForUnlockMethod` -> `updateUnlockMethodAndFinish` -> ` setUnlockMethod`, então achei o método `onPreferenceTreeClick`

<img width="1006" height="317" alt="image" src="https://github.com/user-attachments/assets/db4cded7-8a92-47e2-84c3-dfdd09d75295" />


