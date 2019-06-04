This SelectionService is used like in [Eclipse RCP SelectionService](https://www.eclipse.org/articles/Article-WorkbenchSelections/article.html). All interested members can add as provider to this service and wait for the selection. 

This service can be access by Dependency Injection

```java
@Inject ISelectionService selectionService;
```

or directly

```java
EmfWorkbenchContext.getInstance(ISelectionService.class);
```

A provider should be a type of ObjectProperty. All the views in JavaFX like TableView, TreeView, ListView and ComboBox has a SelectionModel, which returns a ObjectProperty for a selection. So for registrating a selection of a view, this can be implemented like this

```java
EmfWorkbenchContext.getInstance(ISelectionService.class).registerProvider(view.getSelectionModel().selectedItemProperty());
```

It can also register a custom ObjectProperty like the following example. Each time the stringpovider is changed, the ProviderView will inform the service. The interested class can get the current selection or change by the service.

```java
class ProviderView extends EmfView{
   private ObjectProperty<String> stringProvider;
   
   public InterestedMemberView(){
       stringProvider = new SimpleObjectProperty<String>("Hello World");
       EmfWorkbenchContext.getInstance(ISelectionService.class).registerProvider(stringProvider);
   }
}
```

```java
public class RunCommand extends EmfCommand {
	@Override
	public void execute() {
		ISelectionService selectionService = EmfWorkbenchContext.getInstance(ISelectionService.class);
		System.out.println("Run Java Code! Selection: "+selectionService.getSelection().get());
	}
}
```
Observe for changes

```java
public class EmfExampleView extends EmfCommand implements ChangeListener{
	...

        public EmfExampleView(){
            ...
            // This step must be taken to update the view.
            EmfWorkbenchContext.getInstance(ISelectionService.class).addListener(this);
        }

        @Override
	public void changed(ObservableValue observable, Object oldValue, Object newValue) {
		if (newValue!=null) {
			System.out.println(newValue.toString());
		}
	}
}
```
Viewparts can be added as ChangeListener to SelectionService via `EmfWorkbenchContext.getInstance(ISelectionService.class).addListener(this);``or optional via the workbench configuration.

![ChangeListener Registration](https://github.com/chqu1012/de.dc.emf.javafx.xtext.lang/blob/master/de.dc.javafx.xcore.resources/images/11-EmfEdit-Viewpart-Registrate.png)
