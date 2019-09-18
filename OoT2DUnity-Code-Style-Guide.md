# OoT2DUnity Code Style Guide

## Example Class
```c#
using UnityEngine;

[RequireComponent(typeof(SpriteRenderer))]
public class MyMonoBehaviour : MonoBehaviour
{
    // Public, serializable, fields to be modified in the inspector.
    public int foo = 1;
    public bool bar = false;
    public SomeEvent OnFoo; // Events will keep the capital "O" for their names.

    // Public getters/setters.
    public int Bar { get { return bar; } set { bar = value; } }

    // Component references. Prefixed with "m_".
    protected SpriteRenderer m_SpriteRenderer;

    // Private members.
    private int bar;

    #region Unity MonoBehaviour Event Handlers
    void Awake()
    {
        m_SpriteRenderer = GetComponent<SpriteRenderer>();
    }

    void Update()
    {
        // ...
    }
    #endregion

    #region Methods
    /// <summary>
    /// Description.
    /// </summary>
    /// <param name="vector">Param description.</param>
    public void Baz(Vector2 vector)
    {
        // ...
    }

    /// <summary>
    /// Description.
    /// </summary>
    private void Bat()
    {
        if (bar == false) {
            // ...
        }

        // ...
    }
    #endregion
}
```