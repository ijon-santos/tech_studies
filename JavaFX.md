## 🎨 JavaFX

**JavaFX** é um framework para construção de interfaces gráficas (GUI) em aplicações Java modernas.

Ele substituiu o antigo **Swing** como principal toolkit de UI do ecossistema Java.

---

# 📌 O que é tecnicamente?

JavaFX é uma **plataforma de UI declarativa e orientada a propriedades**, usada para:

- Aplicações desktop
    
- Aplicações com gráficos e animações
    
- Sistemas corporativos
    
- Dashboards
    
- Softwares educacionais
    

---

# 🧠 Arquitetura

Uma aplicação JavaFX é composta por:

1. **Stage** → janela principal
    
2. **Scene** → conteúdo da janela
    
3. **Nodes** → elementos visuais (botões, textos, imagens etc.)
    

Hierarquia típica:

Stage  
 └── Scene  
      └── Layout (VBox, HBox, BorderPane...)  
           └── Controls (Button, Label, TextField...)

---

# 🛠 Linguagens usadas

- [[Java]] (principal)
    
- FXML (XML declarativo para layout)
    
- CSS (para estilização)
    

Exemplo mínimo em Java:

import javafx.application.Application;  
import javafx.scene.Scene;  
import javafx.scene.control.Button;  
import javafx.stage.Stage;  
  
public class App extends Application {  
    @Override  
    public void start(Stage stage) {  
        Button btn = new Button("Olá");  
        Scene scene = new Scene(btn, 300, 200);  
        stage.setScene(scene);  
        stage.show();  
    }  
  
    public static void main(String[] args) {  
        launch();  
    }  
}

---

# 🚀 Principais recursos

- UI moderna
    
- Suporte a CSS
    
- Animações
    
- Gráficos (charts)
    
- Suporte a multimídia
    
- Binding de propriedades (reatividade básica)
    

---

# 📉 Situação atual

- Até Java 8, vinha embutido no JDK.
    
- A partir do Java 11, passou a ser distribuído separadamente como **OpenJFX**.
    
- Ainda é mantido ativamente.
    

---

# 🆚 Comparação

|Tecnologia|Tipo|
|---|---|
|AWT|Antiga|
|Swing|Tradicional|
|JavaFX|Moderna|
|Electron|Web-based|
|.NET WPF|Plataforma Microsoft|

---

# 🎯 Quando usar?

Use JavaFX se você:

- Quer criar aplicação desktop em Java
    
- Deseja UI moderna sem depender de navegador
    
- Já trabalha com backend Java