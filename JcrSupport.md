##JcrSupport

Bobcat provides few utility classes that support operations directly on JCR - this allows a fast setup of the initial state for a test run.

##How to start?
Inject jcr util for AEM instance:
```java
  @Inject
  private JcrAuthorUtils jcrAuthorUtils;
```

Initialize jcr session and jcrHelper
```java
  private Session session;

  private JcrHelper jcrHelper;

  @Before
  public void before() throws RepositoryException {
    this.session = jcrAuthorUtils.getSession();
    this.jcrHelper = jcrAuthorUtils.getJcrHelper();
```

###Write a test
```java
  @Test
  public void createNode() throws RepositoryException {
    jcrHelper.createNode("/content", "test", "nt:unstructured");
    assertTrue("Node does not exist", session.nodeExists("/content/test"));
  }
```

