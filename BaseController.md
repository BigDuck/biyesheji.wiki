###BaseController
<em>This</em> is the  base controller ，every controller need extend it,so you will have some founctions without write。
<code>
@Controller_ <p>
public class BaseController {<p>
protected Logger MyLogeer= LoggerFactory.getLogger(this.getClass().getName());//This is a log you can use it directly_ <p>
 protected String MYTAG=this.getClass().getName();<p>
 //it will salve the problem of “CORS” <p>
    public Object toClient(String callbackParam,Object object){ <p>
        if(callbackParam==null){<p>
           return object;
       }else {
          return new JSONPObject(callbackParam,object);
     }
    }
 }
</code>