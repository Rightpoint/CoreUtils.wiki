### Observable Lists

In Java, there is no standard way to let a particular object know about a specific change to another object.  This is why third-party implementations of the `Observer` pattern are popular among developers.  This library provides a very simple `ListObserver` and an `ObservableList`.

To subscribe to an `ObservableList`:

```java

ListObserver<Type> listObserver = new ListObserver<> () {...<Implementation goes here>...}
ObservableList<Type> list = new ObservableListWrapper<>(sourceList); // Concrete implementation of ObservableList
list.getListObserver().addListener(listObserver);

```

Now, any normal `List` action will trigger a callback on the `ListObserver`.

To bundle the notification into one large transaction, you can call:

```java

list.beginTransaction();

// List modifications go here

list.endTransaction(); // Ends list transaction and notifies listener

```


### Categorized List

`CategorizedList` is a container that takes a list of items and places the items into different categories.

To create a `CategorizedList`, pass a source `ObservableList` to the constructor along with an implementation of a `Categorizer`.  The `Categorizer` dictates how the items are to be categorized.  

```java

Categorizer<Type> categorizer = new Categorizer() {
    @Override
    public String[] getCategories(Type data) {
        // Code goes here
    }
};

CategorizedList<Type> categorizedList = new CategorizedList(sourceList, categorizer);

```