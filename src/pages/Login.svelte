<script lang="ts">
  import { navigate } from "svelte-navigator";
  import { auth, providers, firebase } from "../firebase";
  import { userStore } from "../stores/userStore";

  let isLoading = false;
  let errorMessage = "";

  async function handleGoogleLogin() {
    try {
      isLoading = true;
      errorMessage = "";
      await auth.setPersistence(firebase.auth.Auth.Persistence.LOCAL);
      const result = await auth.signInWithPopup(providers.google);
      if (result.user) {
        $userStore = result.user;
        navigate("/");
      }
    } catch (error: any) {
      console.error("Erro ao fazer login com Google:", error);
      if (error.code === "auth/popup-closed-by-user") {
        errorMessage = "Popup fechado. Por favor, tente novamente.";
      } else if (error.code === "auth/popup-blocked") {
        errorMessage = "Popup bloqueado. Verifique as configurações do navegador.";
      } else {
        errorMessage = "Erro ao fazer login. Por favor, tente novamente.";
      }
    } finally {
      isLoading = false;
    }
  }
</script>

<div class="flex flex-col lg:flex-row min-h-screen">
  <!-- Seção de Ilustração -->
  <div class="hidden lg:flex lg:flex-1 bg-gradient-to-br from-blue-50 to-blue-100 items-center justify-center p-8">
    <img
      src="/assets/character.png"
      alt="Ilustração de ensino autônomo"
      class="max-w-md h-auto object-contain"
    />
  </div>

  <!-- Seção de Login -->
  <div class="flex flex-col gap-8 px-6 pt-12 lg:pt-44 flex-1 items-center justify-start lg:justify-center select-none">
    <div class="w-full max-w-sm">
      <h2 class="text-4xl lg:text-5xl text-primary">Digital</h2>
      <h2 class="text-4xl lg:text-5xl font-bold text-primary">Classroom</h2>
    </div>

    <!-- Botão Google -->
    <div class="w-full max-w-sm">
      <button
        on:click={handleGoogleLogin}
        disabled={isLoading}
        class="w-full h-12 rounded-lg hover:bg-blue-500 bg-blue-400 text-white font-bold flex items-center justify-center px-4 gap-3 transition disabled:opacity-60 disabled:cursor-not-allowed"
      >
        {#if !isLoading}
          <img class="h-6" alt="google-icon" src="/assets/icons/google.svg" />
          <span>Continuar com Google</span>
        {:else}
          <span>Entrando...</span>
        {/if}
      </button>
    </div>

    <!-- Mensagem de Erro -->
    {#if errorMessage}
      <div class="w-full max-w-sm bg-red-100 border border-red-400 text-red-700 px-4 py-3 rounded">
        {errorMessage}
      </div>
    {/if}

    <!-- Divisor -->
    <div class="w-full max-w-sm flex items-center gap-4">
      <div class="flex-1 h-px bg-gray-300"></div>
      <span class="text-gray-500 text-sm">ou continue com</span>
      <div class="flex-1 h-px bg-gray-300"></div>
    </div>

    <!-- Formulário de Login Tradicional -->
    <div class="w-full max-w-sm">
      <form class="space-y-4" on:submit|preventDefault>
        <div>
          <label for="email" class="block text-sm font-medium text-gray-700 mb-1">Email</label>
          <input
            type="email"
            id="email"
            placeholder="seu@email.com"
            class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-400 focus:border-transparent outline-none transition"
          />
        </div>
        <div>
          <label for="password" class="block text-sm font-medium text-gray-700 mb-1">Senha</label>
          <input
            type="password"
            id="password"
            placeholder="••••••••"
            class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-400 focus:border-transparent outline-none transition"
          />
        </div>
        <button
          type="submit"
          class="w-full h-10 rounded-lg bg-gray-800 text-white font-bold hover:bg-gray-900 transition"
        >
          Entrar
        </button>
      </form>
    </div>
  </div>

  <!-- Ilustração Mobile -->
  <div class="flex lg:hidden justify-center p-6">
    <img
      src="/assets/character.png"
      alt="Ilustração de ensino autônomo"
      class="max-w-xs h-auto object-contain"
    />
  </div>
</div>
