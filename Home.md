# ToString

El toString() método devuelve una cadena que representa al objeto especificado.

## Sintaxis

cadena.toString() 


Dentro de los métodos de la clase Object hay varios importantes, entre los que podemos citar los métodos toString() que devuelve un tipo String y equals (Object obj) que devuelve un tipo boolean. Veamos primero el método toString(). 

También hay otras maneras de llamar al método toString() de manera implícita. Por ejemplo, siempre que intentes imprimir o transformar a String un objeto, estarás utilizando el método toString():

Ten en cuenta que utilizar la llamada implícita (mediante String.valueOf() o System.out.println()) sigue precisando que la referencia esté inicializada, ya que, de lo contrario, verás el siguiente aviso de error:

### Ejemplo
 
public class Robot {
	
	public static void main(String args[]) {
		Robot robot = new Robot();
    System.out.println(robot);
	}
  
  @Override
  public String toString() {
    return "Hola, soy un robot";
  }
}

### Robot.java:9: error: variable droid might not have been initialized
###  System.out.println(droid);

bibliografia:

https://www.aprenderaprogramar.com/index.php?option=com_content&view=article&id=666:sobreescribir-metodos-tostring-y-equals-en-java-ejemplos-y-ejercicios-resueltos-comparar-objetos-cu00694b&catid=68&Itemid=188

https://developer.mozilla.org/es/docs/Web/JavaScript/Referencia/Objetos_globales/String/toString

https://javautodidacta.es/metodo-tostring-java/

