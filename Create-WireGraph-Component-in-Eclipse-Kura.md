A WireGraph Component appears in the palette of the WireGraph in Kura. You can drag&drop a component in the WireGraph to elaborate data in Kura. A WireGraph Component is basically an input/output component integrated in Kura and OSGi.
# Creating the Component
You need to create a Java Class implementing the following interfaces:
* [ConfigurableComponent](https://download.eclipse.org/kura/docs/api/3.0.0/apidocs/index.html?org/eclipse/kura/configuration/ConfigurableComponent.html).
* [WireEmitter](https://download.eclipse.org/kura/docs/api/3.0.0/apidocs/index.html?org/eclipse/kura/wire/WireEmitter.html)
* [WireReceiver](https://download.eclipse.org/kura/docs/api/3.0.0/apidocs/org/eclipse/kura/wire/WireReceiver.html)

So the code looks like:
```
public class my_wiregraph_component implements WireEmitter, WireReceiver, ConfigurableComponent {}
```

ConfigurableComponent is a Kura artifact, but Kura will not find this component runtime if you leave it like this! You need to instruct first OSGi to load this class as service: (a) OSGi loads the class as service and (b) Kura uses the service as ConfigurableComponent.

How to make this class a discoverable OSGi Service? Use the [@Component ](https://docs.osgi.org/javadoc/osgi.cmpn/7.0.0/org/osgi/service/component/annotations/Component.html) annotation from OSGi.

```
@Component(configurationPolicy = ConfigurationPolicy.REQUIRE,`
        `property = { "input.cardinality.minimum:Integer=1", input.cardinality.maximum:Integer=1", "input.cardinality.default:Integer=1", output.cardinality.minimum:Integer=1", "output.cardinality.maximum:Integer=1", output.cardinality.default:Integer=1" }`
`)`
`public class my_wiregraph_component implements WireEmitter, WireReceiver, ConfigurableComponent {}
```


The input/output properties are read by Kura, probably to build the box in the WireGraph for this component. Of course, the values should be adapted as needed (cardinalty 1, 2, 3 etc. as needed).

The @Component annotation is translated at build-time into the following:
* Text `Service-Component: OSGI-INF/my_wiregraph_component.xml` in the Manifest file of the bundle. This is used by OSGi.
* XML File for the OSGI Service _OSGI-INF/my_wiregraph_component.xml_. I will show you the content of this file later on.

So far you have an _OSGi Service_ that is used by Kura as _ConfigurableComponent_. What is missing? The configuration for this OSGi Service / Kura ConfigurableComponent.
# Attributes of Component: the ObjectClassDefinition (ocd)
You need to create a new class (actually an interface) defining the attributes of your Component:
```
@ObjectClassDefinition(id = "my_wiregraph_component",
                `name = "My cmp configuration",
                `description = "You can configure this box in the WireGraph thanks to OSGi Declarative Service",
                `icon = @Icon(resource = "WatchdogService", size = 32))
`@interface my_wiregraph_component_config {}
```

Of course you might want to actually add some attributes like the following:
```
@interface my_wiregraph_component_config {
         @AttributeDefinition(name = "Enabled", `cardinality = 0, required = true,
           description = "Enabled or not", options = { @Option(label = "on", value = "on"), @Option(label = "off", value = "off") })
        String enabled() default "on";
}
```

The config above is called ocd in OSGi terms.
# Reference the ocd in the previous Component class
At this point you designate the class above with the [@designate](https://docs.osgi.org/javadoc/osgi.cmpn/7.0.0/index.html?org/osgi/service/metatype/annotations/Designate.html) annotation. Also the @designate annotation is an OSGi artifact. 

`@Component(configurationPolicy = ConfigurationPolicy.REQUIRE,`
        `property = { "input.cardinality.minimum:Integer=1", input.cardinality.maximum:Integer=1", "input.cardinality.default:Integer=1", output.cardinality.minimum:Integer=1", "output.cardinality.maximum:Integer=1", output.cardinality.default:Integer=1" }`
`)`
@Designate(factory = true, ocd = my_wiregraph_component_config.class)
`public class my_wiregraph_component implements WireEmitter, WireReceiver, ConfigurableComponent {}`

Don't forget to include factory=true, otherwise OSGi will try to register this component as singletone!
# The ocd translated to xml
The @Designate annotation will create at build-time the so-called [metatype specification](https://docs.osgi.org/specification/osgi.cmpn/7.0.0/service.metatype.html), which is basicaly another XML file: OSGI-INF/metatype/my_wiregraph_component.xml. Its content is similar to the following:

<?xml version="1.0" encoding="UTF-8"?>
<scr:component xmlns:scr="http://www.osgi.org/xmlns/scr/v1.3.0" name="my_wiregraph_component" configuration-policy="require" factory="my_wiregraph_component " activate="activate" deactivate="deactivate" modified="updated">
  <implementation class="my_wiregraph_component"/>
  <service>
    <provide interface="org.eclipse.kura.wire.WireEmitter"/>
    <provide interface="org.eclipse.kura.wire.WireReceiver"/>
    <provide interface="org.eclipse.kura.configuration.ConfigurableComponent"/>
  </service>
  <reference name="WireHelperService" cardinality="1..1" policy="static" interface="org.eclipse.kura.wire.WireHelperService" bind="bindWireHelperService" unbind="unbindWireHelperService"/>
  <property name="output.cardinality.maximum" type="Integer" value="1"/>
  <property name="input.cardinality.maximum" type="Integer" value="1"/>
  <property name="input.cardinality.minimum" type="Integer" value="1"/>
  <property name="output.cardinality.minimum" type="Integer" value="1"/>
  <property name="input.cardinality.default" type="Integer" value="1"/>
  <property name="output.cardinality.default" type="Integer" value="1"/>
</scr:component>
# Finishing the Kura Component methods
To complete the implementation you need to define and annotate the activate method:
```    @Activate
    protected void activate(ComponentContext componentContext, Map<String, Object> properties) {
        this.componentPid = String.valueOf(properties.get(KURA_SERVICE_PID)); //superflous
        this.wireSupport = this.wireHelperService.newWireSupport(this,ServiceReference<WireComponent>) componentContext.getServiceReference()); //Don't forget this!!!
        context = componentContext; //superflous
        updated(properties); //needed
        logger.info("Activated");
    }
```
Next you should write the deactive and update methods. They are for the lifecycle of the Component.
# Finishing the methods for the WireGraph
Finally you should write the onWireReceive method. This is called by the WireGraph service to send data to this component through a "Kura wire".
```
     @Override
     public void onWireReceive(WireEnvelope wireEnvelope) {
        logger.info("Received WireEnvelope");
```