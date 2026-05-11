# IDE-Zed-CriаçãoDeUmProjetoJava

O Zed não tem uma interface gráfica para criar projetos Java como o VS Code (que oferece as opções Maven, Gradle ou No Build Tools). Para resolver isso, a ferramenta `javaproj` foi criada como um comando CLI que replica o comportamento do VS Code ao criar um projeto **No Build Tools**.

> Ferramenta gerada com auxílio do Claude (Anthropic).

---

## O que ele cria

```
MeuApp/
├── src/
│   └── App.java
├── lib/
└── README.md
```

Idêntico ao que o VS Code gera ao selecionar **No Build Tools**.

---

## Instalação

```bash
sudo mv javaproj /usr/local/bin/javaproj
sudo chmod +x /usr/local/bin/javaproj
```

---

## Uso

```bash
javaproj nobuild <nome-do-projeto>
```

**Exemplo:**

```bash
cd ~/projetos
javaproj nobuild MeuApp
```

---

## Compilar e executar o projeto gerado

```bash
cd MeuApp
javac -d bin src/App.java
java -cp bin App
```
