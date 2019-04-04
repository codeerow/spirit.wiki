[](#cook-book)
##  MVVM relationship, Interact with Business logic, ViewState handling
```
/* Use case for fetching data from network/database/... */
class FetchUseCase(private val api: MyAPI) {

    fun execute(request: FetchRequest) : Single<String> {
        api.fetchData(request)
            .doOnSubscribe { state.accept(State.Processing()) }
            .doOnError { state.accept(State.Failure(failures = listOf(throwable))) }
            .doOnSuccess { state.accept(State.Processing()) }
    }
}


/* ViewModel for interacting with business logic */
class AViewModel(private val fetchStringUseCase: FetchUseCase): MvvmViewModel<Unit> {

    val string = MutableLiveData<String>().apply { value = "" }

    init {
        // Bind ViewModel state with use cases. When there is at least one use case with 
        // failure state -> ViewModel state is Failure,
        // if no failures but there is at least one processing use case -> ViewModel state is Processing,
        // else -> ViewModel state is Success
        state.bindsWith(fetchStringUseCase.state)
    }
    
    fun fetchData() {
        fetchStringUseCase.execute(FetchRequest())
            .doOnSuccess(string::postValue)
            .subscribeByViewModel()
    }
}


/* View */
class AFragment : MvvmFragment<Unit>() {
    
    @Inject
    override lateinit var viewModelFactory: ViewModelProvider.Factory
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

        // Observe use case state for animate something. (e.g. button for fetching string)
        viewModel.fetchStringUseCase.state
            doOnNext(::renderFetchingString)
            subscribeByView()
    }

    override fun render(viewState: State) {
        when(viewState) {
            is New -> renderInitialView()
            is Success -> renderSuccessView()
            is Processing -> renderProcessingView()
            is Failure -> renderFailureView(viewState.failures)
        }
    }
    
    // fun renderInitialView()
    // fun renderFetchingString() 
    // ...
}
```

