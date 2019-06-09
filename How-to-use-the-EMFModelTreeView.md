# Minimial configuration to use the EMFModelTreeView
* Create a new plug-in project
* Add several dependencies to created project
```
org.eclipse.emf.edit
de.dc.javafx.efxclipse.runtime
de.dc.javafx.xcore.workbench.event
de.dc.javafx.xcore.workbench.di
de.dc.javafx.xcore.workbench.ui
com.google.inject
```
Further add the emf generated model and model.edit plug-ins
* Created an ExtendendFactory and ExtendendFactoryImpl for the generated model
ExtendedFactory Example

```java
import org.eclipse.emf.ecore.EObject;

import de.dc.spring.bootstrap.blog.model.ModelFactory;

public interface ExtendedBlogFactory extends ModelFactory {

	ExtendedBlogFactory eINSTANCE = ExtendedBlogFactoryImpl.init();
	
	EObject create(int classifierId);
}
```

```java
import org.eclipse.emf.ecore.EObject;
import org.eclipse.emf.ecore.EPackage;

import de.dc.spring.bootstrap.blog.model.ModelPackage;
import de.dc.spring.bootstrap.blog.model.impl.ModelFactoryImpl;

public class ExtendedBlogFactoryImpl extends ModelFactoryImpl implements ExtendedBlogFactory {

	public static ExtendedBlogFactory init() {
		try {
			ExtendedBlogFactory theResourceFactory = (ExtendedBlogFactory) EPackage.Registry.INSTANCE
					.getEFactory(ModelPackage.eNS_URI);
			if (theResourceFactory != null) {
				return theResourceFactory;
			}
		} catch (Exception exception) {
		}
		return new ExtendedBlogFactoryImpl();
	}

	// Todo: This Method is override from the base ModelFactoryImpl, because it doesn't support #create method for ids
	@Override
	public EObject create(int classifierId) {
		switch (classifierId) {
		case ModelPackage.BLOG:
			return createBlog();
		case ModelPackage.TILE_SMALL_SECTION:
			return createTileSmallSection();
		case ModelPackage.STORY_SECTION:
			return createStorySection();
		case ModelPackage.OVERIVEW_SECTION:
			return createOverivewSection();
		case ModelPackage.TITLE_BIG_SECTION:
			return createTitleBigSection();
		case ModelPackage.ABOUT_SECTION:
			return createAboutSection();
		case ModelPackage.WORKFLOW_SECTION:
			return createWorkflowSection();
		case ModelPackage.GALLERY_SECTION:
			return createGallerySection();
		case ModelPackage.GALLERY_MATERIAL_SECTION:
			return createGalleryMaterialSection();
		case ModelPackage.TILE:
			return createTile();
		default:
			throw new IllegalArgumentException("The class '" + classifierId + "' is not a valid classifier, please enhanced the class "+ExtendedBlogFactoryImpl.class.getSimpleName()+"#create(classifierId) in switch case!");
		}
	}
	
}
```
* Create a manager to handle Undo/Redo and model resource
```java
import org.eclipse.emf.ecore.change.util.ChangeRecorder;
import org.eclipse.emf.edit.domain.AdapterFactoryEditingDomain;
import org.eclipse.emf.edit.domain.EditingDomain;
import org.eclipse.emf.edit.provider.ComposedAdapterFactory;
import org.eclipse.emf.edit.provider.ReflectiveItemProviderAdapterFactory;
import org.eclipse.emf.edit.provider.resource.ResourceItemProviderAdapterFactory;

import de.dc.javafx.efxclipse.runtime.command.CommandStackImpl;
import de.dc.javafx.efxclipse.runtime.model.IEmfManager;
import de.dc.spring.bootstrap.blog.model.Blog;
import de.dc.spring.bootstrap.blog.model.impl.ModelFactoryImpl;

public class BlogEmfManager implements IEmfManager<Blog> {
  private Blog root;
  
  private EditingDomain editingDomain;
  
  private ComposedAdapterFactory adapterFactory;
  
  private ChangeRecorder changeRecorder;
  
  private CommandStackImpl commandStack;
  
  public BlogEmfManager() {
    adapterFactory = new ComposedAdapterFactory(ComposedAdapterFactory.Descriptor.Registry.INSTANCE);
    adapterFactory.addAdapterFactory(new ResourceItemProviderAdapterFactory());
    adapterFactory.addAdapterFactory(new org.eclipse.emf.edit.provider.resource.ResourceItemProviderAdapterFactory());
    adapterFactory.addAdapterFactory(new ReflectiveItemProviderAdapterFactory());
    
    commandStack = new CommandStackImpl();
    editingDomain = new AdapterFactoryEditingDomain(adapterFactory, commandStack);
    changeRecorder = new ChangeRecorder();
  }
  
  public Blog getRoot() {
    if (root==null) {
      root = ModelFactoryImpl.eINSTANCE.createBlog();
    }
    return root;
  }
  
  public EditingDomain getEditingDomain() {
    return this.editingDomain;
  }
  
  public ComposedAdapterFactory getAdapterFactory() {
    return this.adapterFactory;
  }
  
  public ChangeRecorder getChangeRecorder() {
    return this.changeRecorder;
  }
  
  public CommandStackImpl getCommandStack() {
    return this.commandStack;
  }
}
```
* Create EMFModelTree
```java
import java.util.Collection;

import org.eclipse.emf.common.command.Command;
import org.eclipse.emf.edit.command.AddCommand;
import org.eclipse.emf.edit.command.CommandParameter;

import de.dc.javafx.efxclipse.runtime.EMFModelTreeView;
import de.dc.javafx.efxclipse.runtime.model.IEmfManager;
import de.dc.javafx.efxclipse.runtime.util.EmfUtil;
import de.dc.javafx.xcore.workbench.event.EventContext;
import de.dc.javafx.xcore.workbench.event.EventTopic;
import de.dc.spring.bootstrap.blog.model.Blog;
import de.dc.spring.bootstrap.blog.model.ModelPackage;
import de.dc.spring.bootstrap.blog.model.ui.factory.ExtendedBlogFactory;
import de.dc.spring.bootstrap.blog.model.ui.manager.BlogEmfManager;
import javafx.beans.value.ObservableValue;
import javafx.scene.control.MenuItem;
import javafx.scene.control.TreeItem;
import javafx.scene.input.MouseEvent;

public class BlogEmfTreeView extends EMFModelTreeView<Blog> {

	public BlogEmfTreeView() {
		addEditingSupport();
	}

	public BlogEmfTreeView(IEmfManager<Blog> manager) {
		super(manager);

		addEditingSupport();
	}
        
        // All fields which want to edit in the emf model treeview should be added.
	private void addEditingSupport() {
		addEditableFor(ModelPackage.eINSTANCE.getBlog_Title());
		addEditableFor(ModelPackage.eINSTANCE.getTile_Title());
	}
	
	@Override
	public void changed(ObservableValue<? extends Object> arg0, Object arg1, Object newValue) {
		if (newValue instanceof TreeItem<?>) {
			TreeItem<?> treeItem = (TreeItem<?>) newValue;
			Object value = treeItem.getValue();
			newMenu.getItems().clear();
			Collection<?> collection = editingDomain.getNewChildDescriptors(value, null);
			for (Object object : collection) {
				if (object instanceof CommandParameter) {
					CommandParameter commandParameter = (CommandParameter) object;
					String name = commandParameter.getValue().getClass().getSimpleName().replace("Impl", "");
					MenuItem item = new MenuItem(name);
					item.setOnAction(event -> {
						int id = EmfUtil.getValueByName(ModelPackage.eINSTANCE, name);
						Command command = AddCommand.create(editingDomain, value, id,
								ExtendedBlogFactory.eINSTANCE.create(id));
						command.execute();
						eventBroker.post(new EventContext<>(EventTopic.COMMAND_STACK_REFRESH, command));
						treeItem.setExpanded(true);
					});
					newMenu.getItems().add(item);
				}
			}
		}
	}

	@Override
	protected void onTreeViewMouseClicked(MouseEvent event) {
		if (treeView.isEditable()) {
			treeView.setEditable(false);
		}
		if (event.getClickCount() == 2) {
			TreeItem<Object> selection = treeView.getSelectionModel().getSelectedItem();
			eventBroker.post(new EventContext(EventTopic.OPEN_EDITOR, selection.getValue()));
		}
	}

	@Override
	protected IEmfManager<Blog> getEmfManager() {
		return new BlogEmfManager();
	}
}
```
* Create a demo application
```java
public class BlogEmfTreeViewDemo extends Application{

	public static void main(String[] args) {
		launch(args);
	}

	@Override
	public void start(Stage primaryStage) throws Exception {
                // Dependency Injection initialization, is required for the workbench ui, here for handle selection service and events
                DIPlatform.add(new WorkbenchModule());
		DIPlatform.init();
		primaryStage.setScene(new Scene(new BlogEmfTreeView(), 1200, 800));
		primaryStage.show();
	}

}
```
# Handle EMFTreeView Selection or Doubleclick
In the BlogEmfTreeView class, a method was override to handle the double click event. It sends a open editor with the selection input to the EventBus (for more information about EventBus, look for Google Guava).

```java
@Override
protected void onTreeViewMouseClicked(MouseEvent event) {
	if (treeView.isEditable()) {
		treeView.setEditable(false);
	}
	if (event.getClickCount() == 2) {
		TreeItem<Object> selection = treeView.getSelectionModel().getSelectedItem();
		eventBroker.post(new EventContext<>(EventTopic.OPEN_EDITOR, selection.getValue()));
	}
}
```

Listen to the selection or doubleclick event, the workbench (e.g. ExampleEmfWorkbench) has subscribe this method. In this method the EventBus is check by topic, it handles only open editor topic. After that the input of the given context is checked by type and opens the right editor. For this example it opens only empty tabs, this should be replaced by editor parts.

```java
@Subscribe
public void openFile(EventContext<?> context) {
	Object input = context.getInput();
        if (context.getEventTopic() == EventTopic.OPEN_EDITOR) {
		if (input instanceof File) {
			File file = (File) input;
			editorArea.getTabs().add(new Tab(file.getName()));
		}else if(input instanceof Tile) {
			Tile tile = (Tile) input;
			editorArea.getTabs().add(new Tab(tile.getTitle()));
		}
	}
}
```