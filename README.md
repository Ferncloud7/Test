import java.util.Scanner;
import java.util.regex.Matcher;
import java.util.regex.Pattern;
import javax.script.ScriptEngine;
import javax.script.ScriptEngineManager;
import javax.script.ScriptException;

public class com{
    public static void main(String[] args) {
        ScriptEngine engine = new ScriptEngineManager().getEngineByName("js");
        Scanner input=new Scanner(System.in);
        String a = "^(\\d+)([+\\-*/])(\\d+)$";
        Pattern pattern = Pattern.compile(a);
        while(true){
        System.out.println("请输入计算式");
        String jss = input.next();
        Matcher matcher = pattern.matcher(jss);
        if(matcher.matches()){String p1 = matcher.group(1);String p2 = matcher.group(2);String p3 = matcher.group(3);
            try {double result = ((Number)engine.eval(jss)).doubleValue();System.out.println(p1+p2+p3+"="+result);
            } catch (ScriptException e) {
                System.out.println("请重新输入");
                break;
            };}else{System.out.println("请重新输入");continue;}
            
