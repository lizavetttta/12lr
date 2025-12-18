import javax.swing.*;
import java.awt.*;
import java.awt.event.*;

public class MiniCalculator extends JFrame {
    
    JTextField display = new JTextField("0");
    double num1 = 0, num2 = 0;
    char op = ' ';
    
    MiniCalculator() {
        setTitle("Калькулятор");
        setSize(250, 300);
        setDefaultCloseOperation(EXIT_ON_CLOSE);
        setLayout(new BorderLayout());
        
        display.setEditable(false);
        display.setFont(new Font("Arial", Font.BOLD, 20));
        add(display, BorderLayout.NORTH);
        
        JPanel buttons = new JPanel(new GridLayout(4, 4));
        
        String[] btnText = {"7","8","9","/","4","5","6","*","1","2","3","-","0","C","=","+"};
        
        for (String text : btnText) {
            JButton btn = new JButton(text);
            btn.addActionListener(new ActionListener() {
                public void actionPerformed(ActionEvent e) {
                    String cmd = e.getActionCommand();
                    
                    if ("0123456789".contains(cmd)) {
                        if (display.getText().equals("0")) {
                            display.setText(cmd);
                        } else {
                            display.setText(display.getText() + cmd);
                        }
                    }
                    else if (cmd.equals("C")) {
                        display.setText("0");
                        num1 = num2 = 0;
                        op = ' ';
                    }
                    else if (cmd.equals("=")) {
                        num2 = Double.parseDouble(display.getText());
                        double result = 0;
                        
                        switch(op) {
                            case '+': result = num1 + num2; break;
                            case '-': result = num1 - num2; break;
                            case '*': result = num1 * num2; break;
                            case '/': 
                                if (num2 != 0) result = num1 / num2;
                                else display.setText("Error");
                                break;
                        }
                        
                        display.setText(String.valueOf(result));
                        num1 = result;
                        op = ' ';
                    }
                    else { // + - * /
                        num1 = Double.parseDouble(display.getText());
                        op = cmd.charAt(0);
                        display.setText("0");
                    }
                }
            });
            buttons.add(btn);
        }
        
        add(buttons, BorderLayout.CENTER);
        setVisible(true);
    }
    
    public static void main(String[] args) {
        new MiniCalculator();
    }
}
