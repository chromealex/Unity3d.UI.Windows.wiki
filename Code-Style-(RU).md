# Common

```CSharp
namespace MW2.Gameplay.Scene {

	public class HeroView : DatabaseMonoItem<HeroView> {

		public float param1;
		public int param2;

		private AnyType paramPrivate1;
		private AnyType paramPrivate2;
		
		private bool anyProperty {
			get;
			private set;
		}

		public void Method(int param1, int param2, bool param3 = false) {

			this.param1 = param1;
			this.param2 = param2;

			if (param3 == true) this.DoSomething();

		}

		public void DoSomething() {

			Debug.LogFormatted("{0}, {1}", this.param1, this.param2);

		}

	}

}
```

Все скрипты проекта должны находиться под namespace MW2.
Дальше уже по смыслу существуют разделения:

![structure](https://github.com/ZillionWhalesLtd/Mushroom-Wars-2/wiki/images/structure.png)
# Холивар на тему скобок.

Я привык писать скобки {} в конце строки. Объяснить причину этого не могу, это привычка.

```
if (...) {

	// something

}
```

Пустые строки в начале и в конце нужны исключительно для быстрого чтения кода.

# Холивар на тему однострочных if

```
if (...) xxx
```

Однострочная запись возможна только в том случае, если выполняется одно и только одно действие. При этом нельзя делать перенос тела на новую строку без скобок.

Такая запись нужна для быстрого однострочного комментирования и избежания лишних строк:

```
if (this.image1 != null) this.image1.Recycle();
if (this.image2 != null) this.image2.Recycle();
```

В коде необходимы такие проверки довольно часто.

# Холивар на тему property

Все названия переменных объявляются с маленькой буквы. Property не исключение. Пример для понимания:

```
this.Setup(this.Something);
```

В данном примере я должен быстро понять, что Something - это ссылка на метод, а не значение свойства. Сомнительным минусом такого подхода является тот факт, что я не могу отличить property от field. Но я считаю, что раз property не может принимать параметров при обращении, то это тот же field. Более того, я стараюсь избегать объявлений property вообще. Лучше объявите метод ;)

# Холивар на тему this

Слово this используется везде в классе для обращения к переменным класса (и базовых) и вызова методов.
Это удобно когда не нужно тратить время на придумывание названий для переменных.

```
public float value;

public float Set(float value) {

	this.value = value;

}
```

Плюсом такого подхода является быстрое прочтение кода и понимание того, где объявлена эта переменная - вне метода или внутри метода.

# Static

Все static переменные должны вызываться с указанием имени класса где они объявлены

```
class A {

	public static int param = 12;

	void Method() {

		Debug.Log(A.param);

	}

}
```

# Const

Константы объявляются большими буквами. Обращение должно быть такое же как и к static.

```
public const int PARAM_SOMETHING_LONG = 123;
```

# return когда и где

В идеале слово return должно употребляться единожды в методе.

```
int Method() {

	var result = 123;

	if (...) {

		result = 234;

	}

	return result;

}
```

# Вызов методов

Никаких предубеждений нет. Хочется все же иногда понимать контекст, а иногда это даже необходимо. Поэтому желателен вызов с контекстом переменных:

```
this.gameObject.SetActive(active: true);
this.image.SetStates(mainState: true, otherState: false, value: 5f);
```

# Editor-функционал

Весь функционал, который хочется делать исключительно в Editor'е должен находиться в ifdef'е UNITY_EDITOR. Таким образом этот код никогда не попадет в продакшн.

```
#if UNITY_EDITOR
public override void OnValidateEditor() {

	base.OnValidateEditor();

	if (this.gameObject.activeSelf == false) return;

	if (this.image == null) this.image = this.GetComponent<Image>();
	if (this.rawImage == null) this.rawImage = this.GetComponent<RawImage>();

}
#endif
```

# Заключение

Если следовать вышеописанным правилам, то можно научиться читать распечатанный кусок кода, оторванный от контекста.