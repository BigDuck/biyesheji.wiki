##use @RequestBody
    function btn_update(listid){
        var jsonStr={"classname":"noname","id": "one","theme": "sf","sliderConfig": "sss"};
        $.ajax({
            type: "POST",
            url: "http://localhost:8080/sliders/add",
            dataType: "json",
            'contentType' : 'application/json',
            data:JSON.stringify(jsonStr),
            success:function(err){
                alert("00")
            },
            error:function(err){

                alert(err);
            }
        });

    }
<br>
then It is Controller
<br><pre><code>
    @RequestMapping(value = "/add", method = RequestMethod.POST)
    @ResponseBody
    public Object addHeader(@RequestBody TbSlider tbSlider,String callbackparam){
        MyLogeer.info("domain"+tbSlider);
        return  super.toClient(callbackparam,null);
    }
</code></pre>
