Graphical User Interface (GUI) - Tutorial básico

## Sumário:
#### **Java Foundation Classes (JFC)**
 - Swing
####	Containers
####	Components
####	LayoutManagers
####	Trabalhando com menus
####	Tratamento de eventos
####	Look & Feel

### Java Foundation Classes (JFC):
- Conjunto de funcionalidades do Java que facilita a criação de interfaces gráficas (GUI) com elementos gráficos e interatividade.
- Os componentes Swing são um subconjunto do que a JFC disponibiliza para o programador.

### Swing: 
- Possui uma série de componentes gráficos que permitem a criação de aplicações com interfaces gráficas ricas, por exemplo:
	- Janelas;
	- Paineis;
	- Caixa de texto;
	- Caixas de seleção;
	- etc.

> Obs.: Existe também suporte a eventos

### Containers: 
- Agrupam componentes.

### Components: 
- São componentes gráficos, como caixas de texto, ícones, caixas de seleção, etc.

### Layout Managers: 
- Gerenciam a forma como os componentes devem ser organizados.

### Containers:
- podem conter diversos componentes.
- podem ter diversos componentes.
- O JFrame é o mais utilizado.

Exemplo: Como criar uma janela simples:

    JFrame frame = new JFrame();
    frame.setSize(1940, 1080);
    frame.setLocation(100, 100);
    frame.setTitle(“Janela Principal”);

    frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
    frame.setVisible(true);


Components: 
-	Componentes gráficos usados para criar a interface gráfica.
-	São inseridos dentro dos containers ou até dentro de outros componentes.
-	O Swing possui uma variedade de componentes, como:
    - Caixas de texto,
    - Combos boxes,
    - Radio bottons,
    - Botões,
    - etc...

### Principais componentes do swing

#### JLabel: permite escrever textos.

    JLabel l = new JLabel();
    l.setText(“Texto”);
    frame.add(l);

#### JTextField: Caixa de texto para entreda de dados.

    JTextField t = new JTextField();
    t.setText(“Texto digitado”);
    t.setColumns(15);
    frame.add(t);

#### JTextArea: Caixa de texto para entrada de dados com suporte a múltiplas linhas.

    JTextArea t = new JTextArea();
    t.setText(“Texto digitado\n em mais de uma linha”);
    t.setRows(5);
    t.setColumns(20);
    frame.add(t);

#### JComboBox: Caixa de seleção de itens.

    JComboBox c = new JComboBox();
    c.addItem(“Item 1”);
    c.addItem(“Item 2”);
    c.addItem(“Item 3”);
    c.addItem(“Item 4”);
    c.addItem(“Item n”);
    frame.add(c)





