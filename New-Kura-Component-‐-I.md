This guide clarifies the integration and separation of Kura from its underlying platform OSGi. Kura runs inside Equinox, an OSGi implementation. Kura is basically a set of OSGi Service Components that interact to each other, like the WebUI, the MQTT Broker etc.

If you want to add your own functionaility to Kura, there is no such a "Kura Component" or "Kura plugin". You create instead an **OSGi Service Component that uses and offers Kura Services**. The details are spread between the Kura documentation and the OSGi documentation, so I am trying to clarify things from different sources here.

# The OSGi Service Component
You can create an OSGi Service Component with the [@Component](https://docs.osgi.org/javadoc/osgi.cmpn/7.0.0/org/osgi/service/component/annotations/Component.html) annotation from OSGi.
```
package com.mycompany.cool.project.impl;
 
import org.osgi.service.component.annotations.Component;
 
@Component
public class MyFirstComponent { }
```
The @Component annotation instructs a special Service Component in Equinox (the "container") to "manage" this OSGI Service Component: for example the container resolves and injects service dependencies and handles configurations.

To show your OSGi Service Component in the Kura UI, you simply need to provide the "org.eclipse.kura.configuration.ConfigurableComponent" service. Kura will discover all Components offering the "ConfigurableComponent" Service and show it in the Admin UI.

# Integration OSGi Service Component in the Kura Admin UI
This is done in a very simple manner. Just implement the empty interface [ConfigurableComponent](https://download.eclipse.org/kura/docs/api/3.0.0/apidocs/index.html?org/eclipse/kura/configuration/ConfigurableComponent.html) of Kura. The interface has no method, so there is no code to add.

```
package com.mycompany.cool.project.impl;
 
import org.osgi.service.component.annotations.Component;
import org.eclipse.kura.configuration.ConfigurableComponent

@Component
public class MyFirstComponent implements ConfigurableComponent { }
```

The javadoc explains this behaviour:
>Marker interface for all Service Component that wants to expose the Configuration through the ConfigurationService. The Configuration Service tracks all OSGi Components which implement the ConfigurableComponent marker interface.

Note that OSGi talks about "[Declarative Services](https://docs.osgi.org/specification/osgi.cmpn/7.0.0/service.component.htm)". The "declaration of a service" is actually done by simply implementing an interface, in this case _ConfigurableComponent_. Additional "declarations" can be done through the @Component Annotation. At build time, the file `OSGI-INF/com.mycompany.cool.project.impl.MyFirstComponent.xml` will be created with all the "service declarations" for OSGi Equinox.

If your class is implementing other interfaces that don't need to be registeres as OSGi services (example: `public class MyFirstComponent implements ConfigurableComponent, MyOwnInterface`), you need to use this instruction: `@Component(service = ConfigurableComponent.class}`

# Admin UI behind the scene
From the javadoc you learn that the Admin UI is not handling your new Component directly, but the Kura [ConfigurationService](https://download.eclipse.org/kura/docs/api/3.0.0/apidocs/org/eclipse/kura/configuration/ConfigurationService.html) is responsible for it.

>The _Configuration Service_ is used to manage the configuration of OSGi Declarative Services implementing the ConfigurableComponent or the SelfConfiguringComponent interface. [...] What it provides over the native OSGi services is the ability to easily access the current configuration of a Configurable Component or a SelfConfiguring Component together with their full Meta Type Object Class Definition, the ability to take snapshots of the current configuration of all managed services or rollback to older snapshots and, finally, the ability to access and manage configurations remotely through the Cloud Service.

Put it straight: thanks to the @ConfigurableComponents marker, Kura can make a Snapshot only of the "Kura Components" ignoring all other OSGi Components. 

# Activation, deactivation, updates
The Lifecycle of a Component is defined and managed by OSGi: activate, deactivate and modified. You need to define these methods and annotate them:

```
package com.mycompany.cool.project.impl;
 
import org.osgi.service.component.annotations.Component;
import org.osgi.service.component.annotations.Activate;
import org.osgi.service.component.annotations.Deactivate;
import org.osgi.service.component.ComponentContext;
import java.util.Map;

@Component
public class MyFirstComponent implements ConfigurableComponent {
  
    private final ComponentContext componentContext; //not necessary but maybe useful
    
    @Activate
    protected void activate(ComponentContext componentContext, Map<String, Object> properties) {
        logger.info(MessageFormat.format("Activating {0}", MyFirstComponent.class));
        updated(); //delegate the handling of the parameters to updated(). Not a must, but it is often done this way.
        this.componentContext = componentContext; //not necessary but maybe useful
    }

    @Deactivate
    protected void deactivate(ComponentContext componentContext) 
    }

    @Modified
    protected void updated(Map<String, Object> properties) {
       //see kura's code for examples
    }
}
```
# Loading the OSGi Service Component without delay
You might want to instruct OSGi to load your Component immediately without delay. I don't think this is necessary: `@Component(immediate = true)`

# Conclusions
So at this point, Equinox will find your OSGi Service Component, register it in its "services container", activate it and announce that it offers the _ConfigurableComponent _Service. Your Component will do whatever it is in the _activate _method.

At this point the _Kura Configuration Serivce_ will find your Component and do the necessery, for example snapshot and Admin UI. You need to define the configuration of a Component: the configuration of a Component is again handled by OSGi.

Again, please bear in mind that OSGi / Equinox handles the Component lifecycle. Kura just looks for the _ConfigurableComponent_ marker (i.e. Java Interface). The _ConfigurableComponent_ marker is actually an OSGi Service. It is a Service that provides no functionality (the Java interface is empty), but Kura uses the "OSGi services container" to find all Components offering the _ConfigurableComponent_ Service.

Jump to [part two](https://github.com/gnunzi/kuradev/wiki/Development-of-a-new-Kura-Component-%E2%80%90-Part-two) to add a configuration object to your OSGi Service Component / Kura Component.

Credit: The code snippets are taken from https://blog.osoco.de/2015/08/osgi-components-simply-simple-part-i/
