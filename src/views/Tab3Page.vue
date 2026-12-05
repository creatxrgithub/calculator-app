<template>
	<ion-page>
		<ion-header>
			<ion-toolbar>
				<ion-title>Unit Convert</ion-title>
			</ion-toolbar>
		</ion-header>
		<ion-content :fullscreen="true">
			<ion-header collapse="condense">
				<ion-toolbar>
					<ion-title size="large">Unit Convert</ion-title>
				</ion-toolbar>
			</ion-header>

			<ion-list>
				<!-- 長度 -->
				<ion-item>
					<ion-label class="category-label">length</ion-label>
					<ion-input
						class="val-input"
						type="number"
						inputmode="decimal"
						:value="rows.length.leftVal"
						@ionInput="onInputChange('length', 'left', $event.detail.value)"
					></ion-input>
					<ion-select
						class="unit-select"
						interface="popover"
						:value="rows.length.leftUnit"
						@ionChange="onUnitChange('length', 'left', $event.detail.value)"
					>
						<ion-select-option v-for="u in lengthUnits" :key="u.key" :value="u.key">
							{{ u.label }}
						</ion-select-option>
					</ion-select>
					<ion-label class="eq-label"> = </ion-label>
					<ion-input
						class="val-input"
						type="number"
						inputmode="decimal"
						:value="rows.length.rightVal"
						@ionInput="onInputChange('length', 'right', $event.detail.value)"
					></ion-input>
					<ion-select
						class="unit-select"
						interface="popover"
						:value="rows.length.rightUnit"
						@ionChange="onUnitChange('length', 'right', $event.detail.value)"
					>
						<ion-select-option v-for="u in lengthUnits" :key="u.key" :value="u.key">
							{{ u.label }}
						</ion-select-option>
					</ion-select>
				</ion-item>

				<!-- 面積 -->
				<ion-item>
					<ion-label class="category-label">area</ion-label>
					<ion-input
						class="val-input"
						type="number"
						inputmode="decimal"
						:value="rows.area.leftVal"
						@ionInput="onInputChange('area', 'left', $event.detail.value)"
					></ion-input>
					<ion-select
						class="unit-select"
						interface="popover"
						:value="rows.area.leftUnit"
						@ionChange="onUnitChange('area', 'left', $event.detail.value)"
					>
						<ion-select-option v-for="u in areaUnits" :key="u.key" :value="u.key">
							{{ u.label }}
						</ion-select-option>
					</ion-select>
					<ion-label class="eq-label"> = </ion-label>
					<ion-input
						class="val-input"
						type="number"
						inputmode="decimal"
						:value="rows.area.rightVal"
						@ionInput="onInputChange('area', 'right', $event.detail.value)"
					></ion-input>
					<ion-select
						class="unit-select"
						interface="popover"
						:value="rows.area.rightUnit"
						@ionChange="onUnitChange('area', 'right', $event.detail.value)"
					>
						<ion-select-option v-for="u in areaUnits" :key="u.key" :value="u.key">
							{{ u.label }}
						</ion-select-option>
					</ion-select>
				</ion-item>

				<!-- 體積 -->
				<ion-item>
					<ion-label class="category-label">volume</ion-label>
					<ion-input
						class="val-input"
						type="number"
						inputmode="decimal"
						:value="rows.volume.leftVal"
						@ionInput="onInputChange('volume', 'left', $event.detail.value)"
					></ion-input>
					<ion-select
						class="unit-select"
						interface="popover"
						:value="rows.volume.leftUnit"
						@ionChange="onUnitChange('volume', 'left', $event.detail.value)"
					>
						<ion-select-option v-for="u in volumeUnits" :key="u.key" :value="u.key">
							{{ u.label }}
						</ion-select-option>
					</ion-select>
					<ion-label class="eq-label"> = </ion-label>
					<ion-input
						class="val-input"
						type="number"
						inputmode="decimal"
						:value="rows.volume.rightVal"
						@ionInput="onInputChange('volume', 'right', $event.detail.value)"
					></ion-input>
					<ion-select
						class="unit-select"
						interface="popover"
						:value="rows.volume.rightUnit"
						@ionChange="onUnitChange('volume', 'right', $event.detail.value)"
					>
						<ion-select-option v-for="u in volumeUnits" :key="u.key" :value="u.key">
							{{ u.label }}
						</ion-select-option>
					</ion-select>
				</ion-item>

				<!-- 溫度 -->
				<ion-item>
					<ion-label class="category-label">temperature</ion-label>
					<ion-input
						class="val-input"
						type="number"
						inputmode="decimal"
						:value="rows.temp.leftVal"
						@ionInput="onInputChange('temp', 'left', $event.detail.value)"
					></ion-input>
					<ion-select
						class="unit-select"
						interface="popover"
						:value="rows.temp.leftUnit"
						@ionChange="onUnitChange('temp', 'left', $event.detail.value)"
					>
						<ion-select-option v-for="u in tempUnits" :key="u.key" :value="u.key">
							{{ u.label }}
						</ion-select-option>
					</ion-select>
					<ion-label class="eq-label"> = </ion-label>
					<ion-input
						class="val-input"
						type="number"
						inputmode="decimal"
						:value="rows.temp.rightVal"
						@ionInput="onInputChange('temp', 'right', $event.detail.value)"
					></ion-input>
					<ion-select
						class="unit-select"
						interface="popover"
						:value="rows.temp.rightUnit"
						@ionChange="onUnitChange('temp', 'right', $event.detail.value)"
					>
						<ion-select-option v-for="u in tempUnits" :key="u.key" :value="u.key">
							{{ u.label }}
						</ion-select-option>
					</ion-select>
				</ion-item>

				<!-- 速度 -->
				<ion-item>
					<ion-label class="category-label">speed</ion-label>
					<ion-input
						class="val-input"
						type="number"
						inputmode="decimal"
						:value="rows.speed.leftVal"
						@ionInput="onInputChange('speed', 'left', $event.detail.value)"
					></ion-input>
					<ion-select
						class="unit-select"
						interface="popover"
						:value="rows.speed.leftUnit"
						@ionChange="onUnitChange('speed', 'left', $event.detail.value)"
					>
						<ion-select-option v-for="u in speedUnits" :key="u.key" :value="u.key">
							{{ u.label }}
						</ion-select-option>
					</ion-select>
					<ion-label class="eq-label"> = </ion-label>
					<ion-input
						class="val-input"
						type="number"
						inputmode="decimal"
						:value="rows.speed.rightVal"
						@ionInput="onInputChange('speed', 'right', $event.detail.value)"
					></ion-input>
					<ion-select
						class="unit-select"
						interface="popover"
						:value="rows.speed.rightUnit"
						@ionChange="onUnitChange('speed', 'right', $event.detail.value)"
					>
						<ion-select-option v-for="u in speedUnits" :key="u.key" :value="u.key">
							{{ u.label }}
						</ion-select-option>
					</ion-select>
				</ion-item>
			</ion-list>
		</ion-content>
	</ion-page>
</template>

<script setup lang="ts">
import {
	IonPage,
	IonHeader,
	IonToolbar,
	IonTitle,
	IonContent,
	IonList,
	IonItem,
	IonLabel,
	IonInput,
	IonSelect,
	IonSelectOption
} from '@ionic/vue';
import { reactive } from 'vue';

type CategoryKey = 'length' | 'area' | 'volume' | 'temp' | 'speed';
type Side = 'left' | 'right';

interface UnitDef {
	key: string;
	label: string;
	toBase?: number; // 相對於該類別基準單位的倍率
}

// 基準：公尺 (m)
const lengthUnits: UnitDef[] = [
	{ key: 'mm', label: 'mm', toBase: 0.001 },
	{ key: 'cm', label: 'cm', toBase: 0.01 },
	{ key: 'm', label: 'm', toBase: 1 },
	{ key: 'km', label: 'km', toBase: 1000 },
	{ key: 'in', label: 'in', toBase: 0.0254 },
	{ key: 'ft', label: 'ft', toBase: 0.3048 },
	{ key: 'yd', label: 'yd', toBase: 0.9144 },
	{ key: 'mi', label: 'mi', toBase: 1609.344 }
];

// 基準：平方公尺 (m^2)
const areaUnits: UnitDef[] = [
	{ key: 'cm2', label: 'cm²', toBase: 0.0001 },
	{ key: 'm2', label: 'm²', toBase: 1 },
	{ key: 'ha', label: 'ha', toBase: 10000 },
	{ key: 'km2', label: 'km²', toBase: 1000000 },
	{ key: 'ft2', label: 'ft²', toBase: 0.09290304 },
	{ key: 'ac', label: 'ac', toBase: 4046.8564224 }
];

// 基準：立方公尺 (m^3)
const volumeUnits: UnitDef[] = [
	{ key: 'ml', label: 'mL', toBase: 0.000001 },
	{ key: 'l', label: 'L', toBase: 0.001 },
	{ key: 'm3', label: 'm³', toBase: 1 },
	{ key: 'gal_us', label: 'gal (US)', toBase: 0.003785411784 },
	{ key: 'floz_us', label: 'fl oz', toBase: 0.0000295735295625 }
];

const tempUnits: UnitDef[] = [
	{ key: 'c', label: '°C' },
	{ key: 'f', label: '°F' },
	{ key: 'k', label: 'K' }
];

// 基準：公尺/秒 (m/s)
const speedUnits: UnitDef[] = [
	{ key: 'mps', label: 'm/s', toBase: 1 },
	{ key: 'kmh', label: 'km/h', toBase: 1000 / 3600 },
	{ key: 'mph', label: 'mph', toBase: 1609.344 / 3600 },
	{ key: 'kn', label: 'kn', toBase: 1852 / 3600 }
];

const unitMapByCategory: Record<CategoryKey, UnitDef[]> = {
	length: lengthUnits,
	area: areaUnits,
	volume: volumeUnits,
	temp: tempUnits,
	speed: speedUnits
};

const formatNum = (n: number): string => {
	if (!Number.isFinite(n)) return '';
	const rounded = Number(n.toPrecision(10));
	return String(rounded);
};

const convertTemp = (val: number, from: string, to: string): number => {
	if (from === to) return val;

	// 先轉成攝氏 (°C)
	let celsius = val;
	if (from === 'f') {
		celsius = ((val - 32) * 5) / 9;
	} else if (from === 'k') {
		celsius = val - 273.15;
	}

	// 再由 °C 轉至目標單位
	if (to === 'c') return celsius;
	if (to === 'f') return (celsius * 9) / 5 + 32;
	if (to === 'k') return celsius + 273.15;
	return celsius;
};

const convertValue = (category: CategoryKey, val: number, fromUnit: string, toUnit: string): number => {
	if (fromUnit === toUnit) return val;
	if (category === 'temp') {
		return convertTemp(val, fromUnit, toUnit);
	}

	const list = unitMapByCategory[category];
	const fromDef = list.find((u) => u.key === fromUnit);
	const toDef = list.find((u) => u.key === toUnit);
	if (!fromDef?.toBase || !toDef?.toBase) return val;

	const baseVal = val * fromDef.toBase;
	return baseVal / toDef.toBase;
};

const rows = reactive({
	length: { leftVal: '1', leftUnit: 'm', rightVal: '100', rightUnit: 'cm' },
	area: { leftVal: '1', leftUnit: 'm2', rightVal: '10000', rightUnit: 'cm2' },
	volume: { leftVal: '1', leftUnit: 'l', rightVal: '1000', rightUnit: 'ml' },
	temp: { leftVal: '0', leftUnit: 'c', rightVal: '32', rightUnit: 'f' },
	speed: { leftVal: '1', leftUnit: 'kmh', rightVal: formatNum(1000 / 3600), rightUnit: 'mps' }
});

let isSyncing = false;

const recalculateFrom = (category: CategoryKey, sourceSide: Side) => {
	if (isSyncing) return;
	isSyncing = true;

	try {
		const row = rows[category];
		const rawStr = sourceSide === 'left' ? row.leftVal : row.rightVal;
		const fromUnit = sourceSide === 'left' ? row.leftUnit : row.rightUnit;
		const toUnit = sourceSide === 'left' ? row.rightUnit : row.leftUnit;

		if (rawStr === '' || rawStr === '-' || rawStr === '.') {
			if (sourceSide === 'left') row.rightVal = '';
			else row.leftVal = '';
			return;
		}

		const num = Number(rawStr);
		if (Number.isNaN(num)) return;

		const converted = formatNum(convertValue(category, num, fromUnit, toUnit));
		if (sourceSide === 'left') {
			row.rightVal = converted;
		} else {
			row.leftVal = converted;
		}
	} finally {
		isSyncing = false;
	}
};

const onInputChange = (category: CategoryKey, side: Side, val: string | number | null | undefined) => {
	if (isSyncing) return;
	const strVal = val === null || val === undefined ? '' : String(val);
	if (side === 'left') {
		rows[category].leftVal = strVal;
	} else {
		rows[category].rightVal = strVal;
	}
	recalculateFrom(category, side);
};

const onUnitChange = (category: CategoryKey, side: Side, unitVal: any) => {
	if (isSyncing || !unitVal) return;
	if (side === 'left') {
		rows[category].leftUnit = String(unitVal);
		recalculateFrom(category, 'left');
	} else {
		rows[category].rightUnit = String(unitVal);
		recalculateFrom(category, 'left');
	}
};
</script>

<style scoped>
ion-item {
	--min-height: 48px;
	--padding-start: 8px;
	--padding-end: 8px;
	--inner-padding-end: 0;
}

.category-label {
	flex: 0 1 clamp(36px, 11vw, 72px);
	min-width: 36px;
	max-width: 72px;
	font-size: clamp(13px, 3.5vw, 16px);
	font-weight: 600;
	margin-right: 4px;
	white-space: nowrap;
}

.val-input {
	flex: 1 1 0;
	min-width: 44px;
	font-size: clamp(13px, 3.6vw, 17px);
	text-align: right;
	--padding-start: 2px;
	--padding-end: 2px;
}

.unit-select {
	flex: 0 1 clamp(54px, 15vw, 96px);
	min-width: 52px;
	max-width: 96px;
	font-size: clamp(12px, 3.3vw, 16px);
	margin-left: 2px;
	--padding-start: 2px;
	--padding-end: 0;
}

.eq-label {
	flex: 0 0 auto;
	min-width: 14px;
	max-width: 22px;
	font-size: clamp(13px, 3.5vw, 16px);
	text-align: center;
	margin: 0 2px;
}

/* 平板或桌面等較大螢幕：自適應放寬 */
@media (min-width: 768px) {
	ion-item {
		--padding-start: 16px;
		--padding-end: 16px;
	}

	.category-label {
		flex: 0 0 96px;
		max-width: 120px;
		font-size: 16px;
		margin-right: 12px;
	}

	.val-input {
		font-size: 17px;
		--padding-start: 6px;
		--padding-end: 6px;
	}

	.unit-select {
		flex: 0 0 110px;
		max-width: 140px;
		font-size: 16px;
		margin-left: 8px;
	}

	.eq-label {
		min-width: 24px;
		font-size: 17px;
		margin: 0 8px;
	}
}
</style>
