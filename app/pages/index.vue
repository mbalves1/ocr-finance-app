<script setup lang="ts">
	import { ref } from 'vue';

	const imagem = ref<File | null>(null);
	const texto = ref('');
	const valorDetectado = ref<string | null>(null);
	const carregando = ref(false);

	function extrairValor(text: string) {
		const regex = /R\$?\s?\d{1,3}(\.\d{3})*,\d{2}/g;
		const valores = text.match(regex);
		return valores ? valores[valores.length - 1] : null;
	}

	async function processarImagem() {
		if (!imagem.value) return;

		carregando.value = true;
		texto.value = '';
		valorDetectado.value = null;

		// 👇 IMPORT DINÂMICO (client-only)
		const Tesseract = (await import('tesseract.js')).default;

		const { data } = await Tesseract.recognize(imagem.value, 'por', {
			logger: (m) => console.log(m),
		});

		texto.value = data.text;
		valorDetectado.value = extrairValor(data.text);
		carregando.value = false;
	}
</script>

<template>
	<div class="min-h-screen bg-gray-100 flex items-center justify-center p-4">
		<div class="bg-white w-full max-w-md rounded-xl shadow p-6 space-y-4">
			<h1 class="text-xl font-bold text-center">OCR de Comprovante 💸</h1>

			<input
				type="file"
				accept="image/*"
				capture="environment"
				class="w-full"
				@change="(e) => (imagem = e.target.files[0])"
			/>

			<button
				@click="processarImagem"
				class="w-full bg-blue-600 text-white py-2 rounded hover:bg-blue-700"
				:disabled="carregando"
			>
				{{ carregando ? 'Lendo imagem...' : 'Ler comprovante' }}
			</button>

			<div
				v-if="valorDetectado"
				class="bg-green-100 text-green-800 p-3 rounded"
			>
				💰 Valor detectado:
				<strong>{{ valorDetectado }}</strong>
			</div>

			<details v-if="texto">
				<summary class="cursor-pointer font-semibold">
					Ver texto completo
				</summary>
				<pre class="mt-2 text-xs bg-gray-100 p-2 rounded max-h-40 overflow-auto"
					>{{ texto }}
        </pre>
			</details>
		</div>
	</div>
</template>
