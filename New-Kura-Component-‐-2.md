Be sure that you did the [Development of a new Kura Component](https://github.com/gnunzi/extending-kura/wiki/New-Kura-Component-%E2%80%90-1) first. Equinox will register a new Component providin the _ConfigurableComponent_ Service. You learned that the _ConfigurableComponent_ Service is basically an empty Java interface used as a "marker" for Kura.

Now you can add the configuration to your Kura Component. Bear in mind that Kura relies on the OSGi Configuration Admin, so you will use OSGi instructions in your code. Here is a definition of the OSGi Configuration Admin:
>Configuration Admin is a service persisting configurations – these configurations are dictionaries where the key is a string and the value can be one of the simple Java types or an array or collection of such a type.

# The Configuration Object
The Configuration is practically defined with a new annotation type: `public @interface MyComponentConfig {}`. Note that this is not an _interface_, but a new annotation type (_@interface_). As a side note, this is referred in OSGi as "[Component Property Type](https://docs.osgi.org/specification/osgi.cmpn/7.0.0/service.component.html#org.osgi.service.component.annotations.ComponentPropertyType)".

Why _@interface_ and not _interface_? See [this blog](https://blog.osoco.de/2015/08/osgi-components-simply-simple-part-ii/):

>Defining an annotation instead of a simple interface has the advantage that we can directly specify default values for each property. If no value for a property is stored in configuration admin, the default value is used.

So here is an example of a configuration object:
```
public @interface MyComponentConfig {
     
    String welcome_message() default "Hello World!";
 
    int welcome_count() default 3;
 
    boolean output_goodbye() default true;
}
```
According to this blog, you can use the configuration object immediatly in the activation code:
```
import org.osgi.service.component.annotations.Activate;
import org.osgi.service.component.annotations.Component;
import org.eclipse.kura.configuration.ConfigurableComponent
 
@Component
public class MyFirstComponent implements ConfigurableComponent {
 
    @Activate
    protected void activate( MyComponentConfig config ) {
        for(int i = 0; i < config.welcome_count(); i++ ) {
            System.out.println(config.welcome_message());
        }
    }
}
```
Interestingly, I always saw the following pattern `protected void activate(Map<String, Object> properties) {}`, but apparently OSGi allows you to use the configuration object directly `protected void activate( MyComponentConfig config )`. This is a big advantage!

When the above component is activated, OSGI tries to get a configuration from the configuration admin. The first time, there is no configuration, so OSGi will take the default values of _MyComponentConfig_. The Kura Configuration Service receives the configuration too and saves it in the snapshot, so next time the values will not come from the default values of _MyComponentConfig_, but from the Kura Snapshot.

# Human readable information for the Kura Admin UI
The Configuration Object so far is not yet ready for the Kura Admin UI. The UI needs some human readable information like a name, a description for the user, valid values etc. This information is specified by OSGi already in the so-called [Metatype Specification](https://docs.osgi.org/specification/osgi.cmpn/7.0.0/service.metatype.html).

OSGi tells you the following:
1. Annotate your configuration object (the @interface) with [@ObjectClassDefinition](https://docs.osgi.org/javadoc/osgi.cmpn/7.0.0/org/osgi/service/metatype/annotations/ObjectClassDefinition.html)
1. Annotate each attribute of your configuration object with [@AttributeDefinition](https://docs.osgi.org/javadoc/osgi.cmpn/7.0.0/org/osgi/service/metatype/annotations/AttributeDefinition.html).

Here is an example:
```
import org.osgi.service.metatype.annotations.AttributeDefinition;
import org.osgi.service.metatype.annotations.ObjectClassDefinition;
 
@ObjectClassDefinition(name = "Hello World Configuration", // The name appearing in the Kura Admin UI
        description = "The configuration for the hello world component." // Longer text in the UI
        )
public @interface MyComponentConfig {
      
    @AttributeDefinition(name="Welcome Message", description="This message is displayed on startup of the component.")
    String welcome_message() default "Hello World!";
  
    @AttributeDefinition(name="Welcome Message Count", description="This is the number of times, the welcome message will be displayed. " +
                              "If less than one, no message will be displayed.")
    int welcome_count() default 3;
  
    @AttributeDefinition(name="Output Goodbye", description="Set this if the component should output a goodbye message.")
    boolean output_goodbye() default true;
}
```
Kura uses this OSGi metatype information identified by _@ObjectClassDefinition_ to populate its Admin UI. 

The metatype information can be more complex, please refer to [@AttributeDefinition](https://docs.osgi.org/javadoc/osgi.cmpn/7.0.0/org/osgi/service/metatype/annotations/AttributeDefinition.html). The following example should generate a list selector in the UI:
```
@AttributeDefinition(name = "Active", cardinality = 0, required = true, //
   description = "You can disable this function", options = {@Option(label = "off", value = "off"),
   Option(label = "on", value = "on")})
   String active() default "on";
```
# Bind the metatype information
The final step is to bind the ocd to the Service Component:
```
import org.osgi.service.metatype.annotations.Designate;
import org.eclipse.kura.configuration.ConfigurableComponent

@Component
@Designate( ocd = MyComponentConfig.class )
public class MyFirstComponent implements ConfigurableComponent {
  
    @Activate
    protected void activate( MyComponentConfig config ) {
    ...
}
```
So again, we are putting together three pieces together:
1. Creation of an OSGi Service Component offering the Kura _ConfigurableComponent _Service
1. Definition of a Configuration Object for that Component. The Configuration is handled by OSGi Admin Service (get/store values including defaults) and by the Kura Configuration Service (management of snapshots).
1. Addition of metatype information. This information is specified in OSGi, but used by the Kura Admin UI only.
# Conclusions
At this point the new OSGi Service Component should appear in the Kura Admin UI as well. Kura will handle the configuration according to its snapshot concept.

Credit: The code snippets are taken from [this blog](https://blog.osoco.de/2015/11/osgi-components-simply-simple-part-iii/).