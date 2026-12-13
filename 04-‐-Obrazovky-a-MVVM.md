# FastBuddy – Obrazovky a MVVM

Tady si ukážeme, jak jsou postavené obrazovky. Aplikace má pět záložek (Časovač, Historie, Statistiky, Přátelé, Nastavení) a několik podstránek. Všechny používají vzor **MVVM** (Model–View–ViewModel).

### Stručný úvod

- **View** (`XxxPage.xaml`) – jen vzhled: rozložení, tlačítka, texty. Píše se v **XAML** (podobně jako layouty v Androidu v XML).
- **ViewModel** (`XxxViewModel.cs`) – stav obrazovky (co se má zobrazit) a příkazy (co se stane po klepnutí). O vzhledu neví nic.
- **Data binding** – View si hodnoty „přiváže“ z ViewModelu. Když se hodnota ve ViewModelu změní, obrazovka se sama překreslí. Nikde nepíšeme `label.Text = …`.
- **Proč MVVM?** Logika obrazovky nezávisí na vzhledu, vzhled se dá měnit bez zásahu do logiky a kód je přehlednější.

---

## 1. Záložky a podstránky (`AppShell.xaml`, `AppShell.xaml.cs`)

`Shell` vytvoří spodní lištu s pěti záložkami:

```xml
<Shell x:Class="FastBuddy.App.AppShell" Shell.FlyoutBehavior="Disabled" …>
    <TabBar>
        <ShellContent Title="{x:Static res:AppResources.Tab_Timer}" Icon="tab_timer.png" Route="timer"
                      ContentTemplate="{DataTemplate views:TimerPage}" />
        <ShellContent Title="{x:Static res:AppResources.Tab_History}" Icon="tab_history.png" Route="history"
                      ContentTemplate="{DataTemplate views:HistoryPage}" />
        <!-- Statistiky, Přátelé, Nastavení … -->
    </TabBar>
</Shell>
```

Podstránky, které nejsou v liště, se registrují jako **trasy** (routes):

```csharp
public AppShell()
{
    InitializeComponent();
    Routing.RegisterRoute(ShellNavigationService.EditRoute, typeof(EditFastPage));   // "edit"
    Routing.RegisterRoute(ShellNavigationService.StagesRoute, typeof(StagesPage));   // "stages"
    Routing.RegisterRoute(ShellNavigationService.SignInRoute, typeof(SignInPage));   // "signin"
}
```

### Přehled obrazovek

| Obrazovka | Co dělá | ViewModel |
|---|---|---|
| `TimerPage` | volba plánu, zahájení a ukončení půstu, kruh průběhu, aktuální fáze | `TimerViewModel` |
| `HistoryPage` | seznam minulých půstů, smazání potažením | `HistoryViewModel` |
| `StatsPage` | statistiky a graf posledních 7 dní | `StatsViewModel` |
| `FriendsPage` | kód pozvánky, přátelé a jejich stav, povzbuzení | `FriendsViewModel` |
| `SettingsPage` | účet, jazyk, vzhled, upozornění, odhlášení | `SettingsViewModel` |
| `EditFastPage` | úprava nebo smazání jednoho půstu | `EditFastViewModel` |
| `StagesPage` | přehled všech 8 fází půstu | `StagesViewModel` |
| `SignInPage` | přihlášení nebo založení účtu e-mailem a kódem | `SignInViewModel` |
| `WelcomePage` | uvítání při prvním spuštění | `WelcomeViewModel` |

---

## 2. ViewModel na příkladu Časovače (`ViewModels/TimerViewModel.cs`)

Používáme knihovnu **CommunityToolkit.Mvvm**. Ta za nás vygeneruje opakující se kód (oznamování změn, příkazy).

```csharp
public sealed partial class TimerViewModel : ObservableObject
{
    private readonly FastService _fasts;

    // Vlastnost, která sama oznámí změnu → obrazovka se překreslí
    [ObservableProperty, NotifyPropertyChangedFor(nameof(HasActiveFast), nameof(IsIdle))]
    public partial Fast? ActiveFast { get; set; }

    public bool HasActiveFast => ActiveFast is not null;
    public bool IsIdle => ActiveFast is null;

    [ObservableProperty] public partial string ElapsedText { get; set; } = "00:00:00";
    [ObservableProperty] public partial double Progress { get; set; }

    // Příkaz – z metody StartAsync vznikne vlastnost StartCommand
    [RelayCommand]
    private async Task StartAsync()
    {
        if (SelectedPlan is null) return;
        try
        {
            DateTimeOffset? start = StartedEarlier ? DateTimeInput.Combine(StartDate, StartTime) : null;
            await _fasts.StartAsync(SelectedPlan.ToPlan(CustomHours), start, NewNote);
            NewNote = null;
            await LoadAsync();
        }
        catch (FastValidationException ex)
        {
            await _dialogs.AlertAsync(AppResources.Timer_CannotStartTitle, ex.Message);
        }
    }
}
```

#### Co dělá `[ObservableProperty]`?
Z jednoho řádku vygeneruje vlastnost, která při změně vyvolá událost `PropertyChanged`. Na tu reaguje binding v XAML. `NotifyPropertyChangedFor(...)` navíc řekne, že se změnily i odvozené vlastnosti (`HasActiveFast`, `IsIdle`).

#### Co dělá `[RelayCommand]`?
Z metody `StartAsync` vytvoří vlastnost `StartCommand` typu `ICommand`. Na ni se dá navázat tlačítko. U asynchronní metody příkaz sám hlídá, aby se nespustil dvakrát najednou.

---

## 3. View – vzhled Časovače (`Views/TimerPage.xaml`)

<img src="images/01-casovac.png" width="300" alt="Časovač s běžícím půstem">

```xml
<ContentPage x:Class="FastBuddy.App.Views.TimerPage"
             x:DataType="vm:TimerViewModel" …>
    <ScrollView>
        <VerticalStackLayout Padding="20,12,20,32" Spacing="16">

            <!-- Běžící půst: zobrazí se jen když HasActiveFast = true -->
            <VerticalStackLayout IsVisible="{Binding HasActiveFast}" Spacing="16">
                <Grid HeightRequest="280" WidthRequest="280" HorizontalOptions="Center">
                    <controls:ProgressRing Progress="{Binding Progress}" Thickness="20" />
                    <Label Text="{Binding ElapsedText}" FontSize="44" … />
                </Grid>
                <Button Text="{x:Static res:AppResources.Timer_EndFast}" Command="{Binding EndCommand}" />
            </VerticalStackLayout>

            <!-- Nový půst: zobrazí se jen když IsIdle = true -->
            <VerticalStackLayout IsVisible="{Binding IsIdle}" Spacing="16">
                <Button Text="{x:Static res:AppResources.Timer_StartFast}" Command="{Binding StartCommand}" />
            </VerticalStackLayout>

        </VerticalStackLayout>
    </ScrollView>
</ContentPage>
```

### Kde a jak přesně funguje propojení?
1. **`x:DataType="vm:TimerViewModel"`** – binding se zkontroluje už při překladu (compiled bindings). Překlep v názvu vlastnosti je chyba kompilace, ne tichá chyba za běhu.
2. **`{Binding ElapsedText}`** – text se vezme z vlastnosti ViewModelu a obnoví se při každé změně.
3. **`Command="{Binding StartCommand}"`** – klepnutí na tlačítko zavolá příkaz.
4. **`{x:Static res:AppResources.Timer_StartFast}`** – text tlačítka v aktuálním jazyce (viz [08 ‐ Upozornění, jazyky a vzhled](08-‐-Upozornění,-jazyky-a-vzhled)).
5. **`IsVisible`** – přepíná mezi stavem „běží půst“ a „nový půst“ bez další stránky.

Code-behind (`TimerPage.xaml.cs`) obsahuje jen minimum. Převezme ViewModel a předá mu události zobrazení stránky:

```csharp
public partial class TimerPage : ContentPage
{
    private readonly TimerViewModel _vm;

    public TimerPage(TimerViewModel vm)      // ViewModel dodá dependency injection
    {
        InitializeComponent();
        BindingContext = _vm = vm;
    }

    protected override async void OnAppearing()   // stránka se zobrazila
    {
        base.OnAppearing();
        await _vm.OnAppearingAsync();             // načte data a spustí časovač
    }

    protected override void OnDisappearing()      // stránka zmizela
    {
        base.OnDisappearing();
        _vm.OnDisappearing();                     // zastaví časovač
    }
}
```

Čas na obrazovce se obnovuje každou sekundu časovačem `IDispatcherTimer`, který běží na hlavním (UI) vlákně. Když stránka není vidět, časovač stojí a nespotřebovává baterii.

---

## 4. Seznam historie (`Views/HistoryPage.xaml`)

<img src="images/02-historie.png" width="300" alt="Historie půstů">

Seznam půstů je `CollectionView`. Ten vykresluje jen položky, které jsou vidět, a při posouvání je recykluje. Potažení prstem doleva (`SwipeView`) nabídne smazání a klepnutí otevře úpravu:

```xml
<RefreshView IsRefreshing="{Binding IsRefreshing}" Command="{Binding LoadCommand}">
    <CollectionView ItemsSource="{Binding Items}" SelectionMode="None">
        <CollectionView.ItemTemplate>
            <DataTemplate x:DataType="vm:FastListItem">
                <SwipeView>
                    <SwipeView.RightItems>
                        <SwipeItems Mode="Execute">
                            <SwipeItem Text="{x:Static res:AppResources.Common_Delete}"
                                       Command="{Binding DeleteCommand, Source={RelativeSource AncestorType={x:Type vm:HistoryViewModel}}}"
                                       CommandParameter="{Binding .}" />
                        </SwipeItems>
                    </SwipeView.RightItems>
                    <Border Style="{StaticResource Card}">
                        <!-- datum, čas od–do, délka, plán, poznámka -->
                    </Border>
                </SwipeView>
            </DataTemplate>
        </CollectionView.ItemTemplate>
    </CollectionView>
</RefreshView>
```

`RelativeSource AncestorType` znamená: „příkaz nehledej v položce seznamu, ale v ViewModelu celé stránky“.

---

## 5. Navigace a dialogy (`Services/NavigationService.cs`, `Services/DialogService.cs`)

ViewModely nevolají `Shell` ani `DisplayAlert` přímo. Používají malé služby, které jdou v testech nahradit:

```csharp
public Task GoToEditAsync(Guid fastId) =>
    Shell.Current.GoToAsync(EditRoute, new Dictionary<string, object> { ["id"] = fastId });
```

Cílový ViewModel si parametr převezme přes rozhraní `IQueryAttributable`:

```csharp
// ViewModels/EditFastViewModel.cs
public async void ApplyQueryAttributes(IDictionary<string, object> query)
{
    if (query.TryGetValue("id", out var v) && v is Guid id)
        await LoadAsync(id);
}
```

Dialogy (potvrzení, výběr z možností, zadání textu) jsou v `DialogService`:

```csharp
public Task<bool> ConfirmAsync(string title, string message, string? accept = null, string? cancel = null) =>
    MainThread.InvokeOnMainThreadAsync(() => Page.DisplayAlertAsync(
        title, message, accept ?? AppResources.Common_Yes, cancel ?? AppResources.Common_Cancel));
```

`MainThread.InvokeOnMainThreadAsync` zajistí, že se dialog zobrazí na hlavním vlákně, i když ho zavoláme z vlákna na pozadí.

---

## 6. Vlastní ovládací prvek – kruh průběhu (`Controls/ProgressRing.cs`)

Kruh na časovači není hotový prvek. Kreslí se ručně přes `Microsoft.Maui.Graphics`:

```csharp
public sealed class ProgressRing : GraphicsView, IDrawable
{
    public static readonly BindableProperty ProgressProperty = BindableProperty.Create(
        nameof(Progress), typeof(double), typeof(ProgressRing), 0d, propertyChanged: Redraw);

    public void Draw(ICanvas canvas, RectF rect)
    {
        // 1) šedá stopa  2) oblouk podle Progress  3) při překročení cíle druhý oblouk jinou barvou
    }
}
```

`BindableProperty` umožňuje na vlastnost `Progress` navázat binding z XAML (`Progress="{Binding Progress}"`). Při každé změně se kruh překreslí.

---

> ### Jak se to dělá v praxi?
> V Androidu se stejný vzor dělá pomocí **ViewModel + LiveData/StateFlow** a **ViewBinding** nebo **Jetpack Compose**. Seznam (`CollectionView`) odpovídá `RecyclerView`: `ItemTemplate` je layout položky (`ViewHolder`) a `ItemsLayout` je `LayoutManager`. Princip je stejný: obrazovka jen zobrazuje stav a posílá akce, logika je ve ViewModelu.
