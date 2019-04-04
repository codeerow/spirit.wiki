###  MVVM relationship
Okay, this is what we need for this essential recipe:
* Model
* ViewModel
* View
* Some salt (for your injuries)
* Dagger (but you can slicing meat with your hand if you like tears and pain)
1. Model is our business logic. We should make an use case for interacting with it:
```
/* Use case for fetching string from network/database/... */
class FetchStringUseCase(private val api: StringAPI //imagine such weird API) : UseCase() {

    fun execute(request: FetchStringRequest) : Single<String> {
        return api.fetch(request)
}
```
2. Create ViewModel and provide your just created use case:
```
/* ViewModel for interacting with business logic */
class AViewModel @Inject(private val fetchStringUseCase: FetchStringUseCase): MvvmViewModel<Unit> {

    val string = MutableLiveData<String>().apply { value = "" }
    
    fun fetchString() {      
        fetchStringUseCase.execute(FetchRequest())          .doOnSuccess(string::postValue)
            .subscribeByViewModel()
    }
}
```
3. And the last, add a view(I use BaseFragment here just for injecting viewmodelsFactory through Dagger, you can find it in the samples for Pandora):
```
class FetchFragment : BaseMvvmFragment<Unit>() {
    
    override val viewModel by lazy { provideViewModel<AViewModel>() }

    
    /* Lifecycle */
    override fun onCreateView(inflater: LayoutInflater, container: ViewGroup?, savedInstanceState: Bundle?): View? {
        return inflater.inflate(R.layout.fragment_a, container, false)
    }

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
        viewModel.string.observe(this, Observer { tvString.text = it })

        RxView.clicks(btnFetchData)
                .subscribeByView { viewModel.fetchData() }
    }
}
```
4. After MVVM created you can add as much salt as you want.

