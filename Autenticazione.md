Passaggi necessari per creare la sezione di autenticazione su Laravel step by step:
1. creare l'ambiente necessario sia per il server che per il client da linea di comando (bash, cmd);
1. installare le librerie di passport per il server, axios per il client vue sempre da linea di comando;
1. OPERAZIONI IN --> ./SERVER 
	back-end	
	modifica dell'env. cp .env.example .env
	creazione database su phpmyadmin ( attivare xampp nei progetti locali)
	creazione delle tabelle con laravel
	creazione delle migrazioni 
	creazione dei controller 
	
1.OPERAZIONI IN --> ./CLIENT
	frontend
	verifico il funzionamento delle api (tramite le chiamate POST), il backend avrà creato un metodo per testare il funzionamento 
	delle API
1. BACKEND
	trasformazione schema Er in migrazioni in rete per il db, prima si creano le tabelle, poi si aggiungono le foreign key
	autenticazione -->  so chi sei puoi entrare
	autorizzazione --> hai il potere di fare delle cose assegnate 

        scrivere cosa succede quando ricevo la richiesta di login (laravael)
		costruire il cosiddetto middleware, una protezione pre-server per avere un controllo
		maggiore sulla request(richiesta)

	si parte a livello pratico dalle Route (Api.php)
	si crea un controller in questo caso php artisan make:: AuthController	
	
	api.php
	Route::post("login", [AuthController::class, "login"]); 
	
	--> si crea un gruppo di funzioni 
	
Route:: group (["middleware" => "auth.api"],function(){
		
		Route::get("logout",[AuthController::class,"logout"]);
		--> qui dentro vanno le funzioni dedicate all'utente nel nostro caso "questionario"		
	});

	
	passport genera delle tabelle dedicate al login 
		php artisan :fresh  --> serve per reinstallare tutte le migrazioni 
	 
	php artisan passport:install
		genererà delle chiavi che immetterà all'interno del database

1. CREAZIONE DEL LOGIN
	api.php > AuthController.php 

		public function login(Request $request){
			$credentials = request(["email","password"]);
			return $credentials;
		} 


1. FRONTEND CREAZIONE DI LOGIN DI TEST
 	creazione di una piccola form di login per testare le informazioni scritte in precedenza
	VUE
	
	<div id = "app">
		<form @submit.prevent= "login()"> --> una volta eseguita la funzione sa che non deve andare avanti 
			<input type = "text" v-model="username">
			<input type = "password" v-model="password">
		<button>Login</button>
		</form>
	</div>


	<script>
		import axios from './axios'
		...
		methods:{
			login(){
				console.log("login?")
				console.log(this.username)
				console.log(this.password)
			}:	
		},		
	</script>

1.
	<script>
		import axios from './axios'
		...
		methods:{
			async login(){			--> fondamentale async
				console.log("login?")
				console.log(this.username)
				console.log(this.password)

				let response = await axios.post();
				console.log(response);
			}:	
		},		
	</script>

	axios = funziona che posso chiamare diverse sue funzione ad esempio nel nostro caso post("http://0.0.0.0:8001",);

	è utile creare degli url possibili per il futuro quando il sito andrà in produzione

1.VALIDARE LA RICHIESTA NEL BACKEND

	authcontroller.php

	public function login(Request $request){
			$request -> validate ([
				"username" =>"required",
				"password" =>"required",
			]);
			
			$credentials = request(["email","password"]);

			return $credentials;
		}
	
	auth.php
	cambiare il modo di autenticazione in api da toker a passport
	providers -> user

	User.php
	class User extends Authenticable
		use ...
		
		è un modello già presente e creato 
			

1.AuthController.php
	
	SOTTO A LOGINN
	if (Auth::attempt($credentials)){
		return "ok";
	}
	return "response()->json([
		"error" => "invalid-credentials"
	]), 401;;


	creare l'utente nel database tramite tinker

	
1. Creare una migrazione per aggiungere almeno un SuperAdmin
	
	AddSuperAdmin
	
	public function up
	{
		$superadmin = new User();
		...
	}

1. AuthController --> devo "beccare l'utente" 
	$token = $user-> createToken("Personal Access Token");
	return [
		"user" => $user,
		"password" => $password,
	]
	
	cmd --> php artisan key:generate
	
	installare passport tramite una migrazione

	Artisan::passport.install();	

		$token = $user-> createToken("Personal Access Token");
	return [
		"user" => $user,
		"password" => $password,
	]
	

1. devo rafforzare il token, proteggerlo dal Local Storage
		return respone()-> json(["logged in user => $user],200)
				...

1. provo a recuperare le informazioni dedicate al possibile utente

1. devo creare un qualcosa che accetti nel middlware client 
	php artisan make:middleware AddAuthHeader
	public function handle(Request $request, Closure $next)
		if($request-> hasCookie("_token")){
		$cookie = Cookie::get("_token");

		$request-> headers -> add([
		"Authorizations ...]);
	}
1.
	Kernel.php
	Aggiungere il pallino middlware chiamato 'auth.api'

	aggingere le priorità dei middleware 

1. axios.defaults.withCredentials = true --> sue vue 
	su kernel.php --> defaults.credentials = true;

php artisan config clear
php artisan config cache 


1.dare delle priority all'interno del kernel 
    protected $middlewareGroups = [
        'web' => [
            \App\Http\Middleware\EncryptCookies::class,
            \Illuminate\Cookie\Middleware\AddQueuedCookiesToResponse::class,
            \Illuminate\Session\Middleware\StartSession::class,
            // \Illuminate\Session\Middleware\AuthenticateSession::class,
            \Illuminate\View\Middleware\ShareErrorsFromSession::class,
            \App\Http\Middleware\VerifyCsrfToken::class,
            \Illuminate\Routing\Middleware\SubstituteBindings::class,
        ],

        'api' => [
            'throttle:api',
            \Illuminate\Routing\Middleware\SubstituteBindings::class,
        ],


        'auth.api' =>[
            \App\Http\Middleware\AddAuthHeader::class,
            "auth:api"
        ]
    ];

    protected $middlewarePriority = [
        \App\Http\Middleware\AddAuthHeader::class,
        \App\Http\Middleware\Authenticate::class,
    ];


1. Authcontroiller.php 
	     $request->user()->token()->revoke();
        $cookie = Cookie::forget('sessionToken');
        return response()
            ->json([
                "message" => "logout_ok"
            ], 200)
            ->withCookie($cookie);
		

