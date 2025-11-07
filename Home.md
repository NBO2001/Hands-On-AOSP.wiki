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