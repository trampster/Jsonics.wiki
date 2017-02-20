
# Jsonic
The aim of Jsonic is to use Reflection.Emit to create optimized json parsers/serializers at runtime.

## usage
    //create an optimized Json converter for type Person
    var jsonConverter = JsonicFactory.Compile<Person>();
    
    //serilize a person instance
    string json = jsonCoverter.ToJson(new Person(){FirstName="Luke", LastName="Skywalker"});