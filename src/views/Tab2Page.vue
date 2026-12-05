<template>
	<ion-page>
		<ion-content :fullscreen="true">
			<ion-header collapse="fade">
				<ion-toolbar>
					<ion-title size="large">hashcoder</ion-title>
				</ion-toolbar>
			</ion-header>

			<ion-item>
				<ion-textarea v-model="refText" :style="{ wdith: '100%' }" placeholder="text to hash"
					:rows="5"
					@ion-input="calcHash">
					</ion-textarea>
			</ion-item>

			<ion-item v-for="(value, key) in refHashcodes" :key="key">
				<ion-input :label="value.hashName" type="text" :value="value.hashCode" readonly></ion-input>
			</ion-item>
		</ion-content>
	</ion-page>
</template>

<script setup lang="ts">
import { IonPage, IonHeader, IonToolbar, IonTitle, IonContent, IonInput, IonLabel, IonItem, IonTextarea } from '@ionic/vue';
import { ref, reactive } from 'vue';

import { CRC32 } from "@tsxper/crc32";
import { Md5 } from "md5-typescript";


const crc32 = new CRC32();



//const refText = ref('修方寸爲納天地#守靈臺以會陰陽');
const refText = ref('');

const refHashcodes = reactive([]);

const refHashs = reactive([
	'CRC32', 'MD5',
	'SHA-1', 'SHA-256', 'SHA-384', 'SHA-512'
]);



// Example using Web Crypto API for hashing

//https://developer.mozilla.org/en-US/docs/Web/API/Crypto/subtle

//The Web Crypto API supports several hash algorithms for cryptographic operations like generating message digests. The supported hash algorithms are SHA-1, SHA-256, SHA-384, and SHA-512. These can be used with the SubtleCrypto.digest() method to generate a hash value from input data.


const hashData = async(data: string): Promise<ArrayBuffer> => {
	const encoder = new TextEncoder();

	for(const hash of refHashs) {
		switch(hash) {
			case 'CRC32':
				refHashcodes.push({ hashName: hash, hashCode: crc32.calculate(refText.value).toString(16).toUpperCase() });
				break;
			case 'MD5':
				refHashcodes.push({ hashName: hash, hashCode: Md5.init(refText.value).toUpperCase() });
				break;
			default:
				const dataBuffer = encoder.encode(data);
				const hashBuffer = await crypto.subtle.digest(hash, dataBuffer);
				//const decoder = new TextDecoder();
				const hashArray = Array.from(new Uint8Array(hashBuffer));
				const hashHex = hashArray.map(b => b.toString(16).padStart(2, '0')).join('');
				refHashcodes.push({ hashName: hash, hashCode: hashHex.toUpperCase() });
		}
	}
}

//hashData(refText.value);


const calcHash = async() => {
	refHashcodes.length = 0;
	hashData(refText.value);
};


</script>
