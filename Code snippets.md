# `"Sacrifice"` for the test.
All tests are carried out on the example of [1.apk](/test/1.apk). You can download it in the `test` folder

Class for the test:

```cs
using UnityEngine;
using TMPro;
using System;
using ForTwoClass;

public class TestClass : TestVirtual
{
    public int Field1;
    public float Field2;
    public static int Field3;
    private const int field6 = 679;
    private const float field7 = 23.345f;
    private const string field8 = "Isn't Const";
    private const uint field9 = 414141412;
    private const bool field10 = true;
    private const int field11 = -12414;
    private const int field12 = 5;
    public TestStruct Field13 = new TestStruct(2345, 1234);
    private ForTwoClass.TestClass field14 = new ForTwoClass.TestClass(1);
    private TestGenericClass<int> field15 = new TestGenericClass<int>();
    public string Field16;

    private System.Random random = new System.Random(DateTime.UtcNow.GetHashCode());

    private GameObject[] textFields;
    private GameObject[] textFieldsMethods;
    private void Start()
    {
        Field1 = 1;
        Field2 = 2;
        Field3 = 3;
        Field16 = "For String api";

        textFields = GameObject.FindGameObjectsWithTag("Field");
        textFieldsMethods = GameObject.FindGameObjectsWithTag("FieldMethod");

        UpdateTextField();
    }

    public int GetField4()
    {
        return random.Next(0, 30) + GetOne() + GetTwo();
    }

    private static int GetTwo()
    {
        return TestClass.field12;
    }

    public override int GetOne()
    {
        return 100;
    }

    public int GetField5()
    {
        return (int)TestEnum.var4;
    }

    public string GetField13()
    {
        return this.Field13.ToString();
    }

    public void UpdateTextField()
    {
        Debug.Log(textFields.Length);

        Type testClass = GetType();

        foreach(GameObject textField in textFields)
        {
            string nameField = textField.name;
            Debug.Log(nameField);
            textField.GetComponent<TextMeshProUGUI>().text = String.Format("{0} = {1}", nameField, testClass.GetField(nameField).GetValue(this));
        }

        foreach (GameObject textField in textFieldsMethods)
        {
            string nameField = textField.name;
            Debug.Log(nameField);
            textField.GetComponent<TextMeshProUGUI>().text = String.Format("{0} = {1}", nameField, testClass.GetMethod("Get" + nameField).Invoke((object)this, null));
        }
    }
}

public enum TestEnum:int
{
    var1,
    var2,
    var3,
    var4,
}


public struct TestStruct
{
    private int field1;
    private float field2;
    private string field3;
    public TestStruct(
        int Field1,
        float Field2)
    {
        this.field1 = Field1;
        this.field2 = Field2;
        this.field3 = "Test String";
    }

    public override string ToString()
    {
        return $"[{this.field1}, {this.field2}, {this.field3}]";
    }
}


namespace ForTwoClass
{
    public class TestClass
    {
        private int field1;

        public TestClass(int Field1)
        {
            field1 = Field1;
        }
    }

    public class TestVirtual : MonoBehaviour
    {
        public virtual int GetOne()
        {
            return 1;
        }
    }
}

public abstract class TestAbstractClass<T>
{
    public abstract T GetValue();

    public abstract void TestAbstractMethod();

    private void SetValue()
    {
        return;
    }
}
public class TestGenericClass<T> : TestAbstractClass<T>
{
    public override T GetValue()
    {
        return default(T);
    }

    public override void TestAbstractMethod()
    {
        return;
    }
}
```

By pressing the `Update` button, the application updates the text on the screen.
