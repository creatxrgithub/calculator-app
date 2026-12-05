<template>
	<ion-page>
		<ion-content :fullscreen="true">
			<ion-header collapse="fade">
				<ion-toolbar>
					<ion-title size="large">calculator</ion-title>
				</ion-toolbar>
			</ion-header>

			<ion-grid>
				<ion-row>
					<ion-col span="4">
						<div class="editor-wrapper" ref="refEditorWrapper">
							<div
								class="highlight-backdrop"
								:style="backdropStyle"
								aria-hidden="true"
							>
								<template v-for="(seg, idx) in highlightedSegments" :key="idx">
									<mark v-if="seg.active" class="token-highlight">{{ seg.text }}</mark>
									<span v-else>{{ seg.text }}</span>
								</template>
							</div>
							<ion-textarea
								id="inputArea"
								ref="refInputArea"
								class="editor-textarea"
								placeholder="input here"
								:style="{ fontSize: '24px', cursor: 'text', caretColor: '#ff7a18' }"
								v-model="refExpression"
								@click="handleTextareaClick"
								rows="5"
								:autoGrow="true"
								readonly
							></ion-textarea>
						</div>
					</ion-col>
				</ion-row>
				<ion-row>
					<ion-col><ion-button :style="{'min-width': '100%'}" @click="btnClear">clear</ion-button></ion-col>
					<ion-col><ion-button :style="{'min-width': '100%'}" @click="btnDel">delete</ion-button></ion-col>
					<ion-col><ion-button :style="{'min-width': '100%'}" @click="btnInsert('(')">(</ion-button></ion-col>
					<ion-col><ion-button :style="{'min-width': '100%'}" @click="btnInsert(')')">)</ion-button></ion-col>
				</ion-row>
				<ion-row>
					<ion-col><ion-button :style="{'min-width': '100%'}" @click="btnConvertBase('bin')">bin</ion-button></ion-col>
					<ion-col><ion-button :style="{'min-width': '100%'}" @click="btnConvertBase('hex')">hex</ion-button></ion-col>
					<ion-col><ion-button :style="{'min-width': '100%'}" @click="btnConvertBase('dec')">dec</ion-button></ion-col>
					<ion-col><ion-button :style="{'min-width': '100%'}" @click="btnInsert('%')">%mod</ion-button></ion-col>
				</ion-row>
				<ion-row>
					<ion-col><ion-button :style="{'min-width': '100%'}" @click="btnInsert('**')">**pow</ion-button></ion-col>
					<ion-col><ion-button :style="{'min-width': '100%'}" @click="btnToggleFunc('sqrt')">sqrt()</ion-button></ion-col>
					<ion-col><ion-button :style="{'min-width': '100%'}" @click="btnToggleFunc('abs')">abs()</ion-button></ion-col>
					<ion-col><ion-button :style="{'min-width': '100%'}" @click="btnInsert('/')">/</ion-button></ion-col>
				</ion-row>
				<ion-row>
					<ion-col><ion-button :style="{'min-width': '100%'}" @click="btnInsert('7')">7</ion-button></ion-col>
					<ion-col><ion-button :style="{'min-width': '100%'}" @click="btnInsert('8')">8</ion-button></ion-col>
					<ion-col><ion-button :style="{'min-width': '100%'}" @click="btnInsert('9')">9</ion-button></ion-col>
					<ion-col><ion-button :style="{'min-width': '100%'}" @click="btnInsert('*')">*</ion-button></ion-col>
				</ion-row>
				<ion-row>
					<ion-col><ion-button :style="{'min-width': '100%'}" @click="btnInsert('4')">4</ion-button></ion-col>
					<ion-col><ion-button :style="{'min-width': '100%'}" @click="btnInsert('5')">5</ion-button></ion-col>
					<ion-col><ion-button :style="{'min-width': '100%'}" @click="btnInsert('6')">6</ion-button></ion-col>
					<ion-col><ion-button :style="{'min-width': '100%'}" @click="btnInsert('-')">-</ion-button></ion-col>
				</ion-row>
				<ion-row>
					<ion-col><ion-button :style="{'min-width': '100%'}" @click="btnInsert('1')">1</ion-button></ion-col>
					<ion-col><ion-button :style="{'min-width': '100%'}" @click="btnInsert('2')">2</ion-button></ion-col>
					<ion-col><ion-button :style="{'min-width': '100%'}" @click="btnInsert('3')">3</ion-button></ion-col>
					<ion-col><ion-button :style="{'min-width': '100%'}" @click="btnInsert('+')">+</ion-button></ion-col>
				</ion-row>
				<ion-row>
					<ion-col><ion-button :style="{'min-width': '100%'}" @click="btnToggleSign">+/-</ion-button></ion-col>
					<ion-col><ion-button :style="{'min-width': '100%'}" @click="btnInsert('0')">0</ion-button></ion-col>
					<ion-col><ion-button :style="{'min-width': '100%'}" @click="btnInsert('.')">.</ion-button></ion-col>
					<ion-col><ion-button :style="{'min-width': '100%'}" @click="btnCalc">=</ion-button></ion-col>
				</ion-row>
				<ion-row>
					<ion-col><ion-button :style="{'min-width': '100%'}" @click="btnInsert('a')">a</ion-button></ion-col>
					<ion-col><ion-button :style="{'min-width': '100%'}" @click="btnInsert('b')">b</ion-button></ion-col>
					<ion-col><ion-button :style="{'min-width': '100%'}" @click="btnInsert('c')">c</ion-button></ion-col>
					<ion-col><ion-button :style="{'min-width': '100%'}"></ion-button></ion-col>
				</ion-row>
				<ion-row>
					<ion-col><ion-button :style="{'min-width': '100%'}" @click="btnInsert('d')">d</ion-button></ion-col>
					<ion-col><ion-button :style="{'min-width': '100%'}" @click="btnInsert('e')">e</ion-button></ion-col>
					<ion-col><ion-button :style="{'min-width': '100%'}" @click="btnInsert('f')">f</ion-button></ion-col>
					<ion-col><ion-button :style="{'min-width': '100%'}" @click="btnInsert(',')">,</ion-button></ion-col>
				</ion-row>
			</ion-grid>
		</ion-content>
	</ion-page>
</template>

<script setup lang="ts">
import { IonPage, IonHeader, IonToolbar, IonTitle, IonContent, IonGrid, IonCol, IonRow, IonTextarea, IonButton } from '@ionic/vue';
import { onIonViewWillLeave, onIonViewDidEnter } from '@ionic/vue';
import { ref, computed, onMounted } from 'vue';
import { Preferences } from '@capacitor/preferences';

const refExpression = ref('123+456*789\n798+456*123');
const refInputArea = ref();
const refEditorWrapper = ref<HTMLElement | null>(null);

const refActiveRange = ref<{ start: number; end: number } | null>(null);
const refCursorPos = ref<number>(refExpression.value.length);

const backdropStyle = ref<Record<string, string>>({
	paddingTop: '12px',
	paddingRight: '16px',
	paddingBottom: '12px',
	paddingLeft: '16px',
	fontSize: '24px',
	lineHeight: '1.5',
	transform: 'translate(0px, 0px)'
});

const syncBackdropMetrics = async () => {
	const nativeEl: HTMLTextAreaElement | undefined = await refInputArea.value?.$el?.getInputElement?.();
	const wrapperEl = refEditorWrapper.value;
	if (!nativeEl || !wrapperEl) return;

	const elRect = nativeEl.getBoundingClientRect();
	const wrapRect = wrapperEl.getBoundingClientRect();
	const cs = window.getComputedStyle(nativeEl);

	const offsetX = elRect.left - wrapRect.left - nativeEl.scrollLeft;
	const offsetY = elRect.top - wrapRect.top - nativeEl.scrollTop;

	backdropStyle.value = {
		paddingTop: cs.paddingTop,
		paddingRight: cs.paddingRight,
		paddingBottom: cs.paddingBottom,
		paddingLeft: cs.paddingLeft,
		fontSize: cs.fontSize,
		lineHeight: cs.lineHeight,
		fontFamily: cs.fontFamily,
		letterSpacing: cs.letterSpacing,
		width: `${nativeEl.clientWidth}px`,
		height: `${nativeEl.clientHeight}px`,
		transform: `translate(${offsetX}px, ${offsetY}px)`
	};
};

onMounted(async () => {
	await syncBackdropMetrics();
});

const setHistory = async () => {
	const keyName = 'history';
	await Preferences.set({
		key: keyName,
		value: refExpression.value.toString()
	});
};

const getHistory = async () => {
	const keyName = 'history';
	const record: any = await Preferences.get({ key: keyName });
	if (record?.value !== null && record?.value !== undefined) {
		refExpression.value = record.value;
		refCursorPos.value = refExpression.value.length;
	}
	await syncBackdropMetrics();
};

onIonViewWillLeave(async () => {
	await setHistory();
});

onIonViewDidEnter(async () => {
	await getHistory();
});

const NUMBER_CHAR_RE = /[0-9a-fA-FxXbB.]/;
const OP_CHAR_RE = /[\+\-\*\/\%]/;

const highlightedSegments = computed(() => {
	const text = refExpression.value ?? '';
	const range = refActiveRange.value;
	if (!range || range.start < 0 || range.end <= range.start || range.end > text.length) {
		return [{ text, active: false }];
	}
	return [
		{ text: text.slice(0, range.start), active: false },
		{ text: text.slice(range.start, range.end), active: true },
		{ text: text.slice(range.end), active: false }
	];
});

// 只把游標放回指定位置，不再用高亮區塊去限制游標
const setCursorOnly = async (pos: number, text?: string) => {
	const currentText = text ?? refExpression.value ?? '';
	const validPos = Math.max(0, Math.min(pos, currentText.length));
	refCursorPos.value = validPos;

	const nativeTextArea: HTMLTextAreaElement | undefined = await refInputArea.value?.$el?.getInputElement?.();
	if (nativeTextArea) {
		nativeTextArea.value = currentText;
		nativeTextArea.setSelectionRange(validPos, validPos);
		nativeTextArea.focus();
	}
	await syncBackdropMetrics();
};

const findEqualInLine = (text: string, pos: number): number => {
	const safePos = Math.min(Math.max(pos, 0), text.length);
	let lineStart = safePos;
	while (lineStart > 0 && text[lineStart - 1] !== '\n') {
		lineStart--;
	}
	let lineEnd = safePos;
	while (lineEnd < text.length && text[lineEnd] !== '\n') {
		lineEnd++;
	}
	const eqIdx = text.slice(lineStart, lineEnd).indexOf('=');
	return eqIdx === -1 ? -1 : lineStart + eqIdx;
};

// 根據實際 selectionStart 決定要高亮哪個數值或運算符
const pickTargetIndex = (text: string, selStart: number): number => {
	if (!text) return 0;
	const clamped = Math.max(0, Math.min(selStart, text.length));
	if (clamped < text.length && (NUMBER_CHAR_RE.test(text[clamped]) || OP_CHAR_RE.test(text[clamped]))) {
		return clamped;
	}
	if (clamped > 0 && (NUMBER_CHAR_RE.test(text[clamped - 1]) || OP_CHAR_RE.test(text[clamped - 1]))) {
		return clamped - 1;
	}
	return clamped;
};

const findNumberRangeInBounds = (
	text: string,
	charIdx: number,
	boundStart = 0,
	boundEnd = text.length
): { start: number; end: number } | null => {
	if (!text || boundEnd <= boundStart) return null;
	if (charIdx < boundStart || charIdx >= boundEnd) return null;
	if (!NUMBER_CHAR_RE.test(text[charIdx])) return null;

	let start = charIdx;
	let end = charIdx + 1;
	while (start > boundStart && NUMBER_CHAR_RE.test(text[start - 1])) start--;
	while (end < boundEnd && NUMBER_CHAR_RE.test(text[end])) end++;

	const candidate = text.slice(start, end);
	if (!/[0-9a-fA-F]/.test(candidate)) return null;

	return { start, end };
};

const findOpRangeInBounds = (
	text: string,
	charIdx: number,
	boundStart = 0,
	boundEnd = text.length
): { start: number; end: number } | null => {
	if (!text || boundEnd <= boundStart) return null;
	if (charIdx < boundStart || charIdx >= boundEnd) return null;
	if (!OP_CHAR_RE.test(text[charIdx])) return null;

	let start = charIdx;
	let end = charIdx + 1;
	while (start > boundStart && OP_CHAR_RE.test(text[start - 1])) start--;
	while (end < boundEnd && OP_CHAR_RE.test(text[end])) end++;

	return { start, end };
};

const findNumberRangeAt = (text: string, pos: number): { start: number; end: number } | null => {
	const idx = pickTargetIndex(text, pos);
	return findNumberRangeInBounds(text, idx, 0, text.length);
};

const handleTextareaClick = async () => {
	await syncBackdropMetrics();
	const nativeTextArea: HTMLTextAreaElement = await refInputArea.value.$el.getInputElement();
	const rawStart: number = nativeTextArea.selectionStart ?? refCursorPos.value;
	const text: string = nativeTextArea.value ?? '';

	refCursorPos.value = Math.max(0, Math.min(rawStart, text.length));

	const hitIdx = pickTargetIndex(text, rawStart);
	const eqIdx = findEqualInLine(text, hitIdx);

	if (eqIdx !== -1 && hitIdx > eqIdx) {
		let lineEnd = eqIdx;
		while (lineEnd < text.length && text[lineEnd] !== '\n') lineEnd++;
		refActiveRange.value = findNumberRangeInBounds(text, hitIdx, eqIdx + 1, lineEnd);
		return;
	}

	const upperBound = eqIdx !== -1 ? eqIdx : text.length;
	const numRange = findNumberRangeInBounds(text, hitIdx, 0, upperBound);
	if (numRange) {
		refActiveRange.value = numRange;
		return;
	}

	const opRange = findOpRangeInBounds(text, hitIdx, 0, upperBound);
	if (opRange) {
		refActiveRange.value = opRange;
		return;
	}

	refActiveRange.value = null;
};

const btnToggleFunc = async (fnName: 'sqrt' | 'abs') => {
	const areaNativeEl = await refInputArea.value.$el.getInputElement();
	const text: string = areaNativeEl.value ?? '';
	const curPos = Math.max(0, Math.min(areaNativeEl.selectionStart ?? refCursorPos.value, text.length));

	const eqIdx = findEqualInLine(text, curPos);
	if (eqIdx !== -1 && curPos > eqIdx) return;

	const hitIdx = pickTargetIndex(text, curPos);
	const singleRange = findNumberRangeInBounds(text, hitIdx, 0, eqIdx !== -1 ? eqIdx : text.length);
	if (!singleRange) return;

	const numStr = text.slice(singleRange.start, singleRange.end);
	const prefix = `${fnName}(`;
	const beforeText = text.slice(0, singleRange.start);
	const afterText = text.slice(singleRange.end);

	const prefixIdx = beforeText.lastIndexOf(prefix);
	const hasMatchingPrefix =
		prefixIdx !== -1 &&
		beforeText.slice(prefixIdx + prefix.length).trim() === '';

	const closeParenIdx = afterText.indexOf(')');
	const hasMatchingSuffix =
		closeParenIdx !== -1 &&
		afterText.slice(0, closeParenIdx).trim() === '';

	let updatedText = text;
	let nextCursor = curPos;

	if (hasMatchingPrefix && hasMatchingSuffix) {
		const wrapStart = prefixIdx;
		const wrapEnd = singleRange.end + closeParenIdx + 1;
		updatedText = text.slice(0, wrapStart) + numStr + text.slice(wrapEnd);
		refActiveRange.value = { start: wrapStart, end: wrapStart + numStr.length };
		nextCursor = wrapStart + numStr.length;
	} else {
		const wrapped = `${fnName}(${numStr})`;
		updatedText = text.slice(0, singleRange.start) + wrapped + text.slice(singleRange.end);
		const innerStart = singleRange.start + prefix.length;
		refActiveRange.value = { start: innerStart, end: innerStart + numStr.length };
		nextCursor = singleRange.start + wrapped.length;
	}

	refExpression.value = updatedText;
	await setCursorOnly(nextCursor, updatedText);
};

// 將任意支援的進制字串（含小數，如 61.0155、0b...、0x...）轉為十進制數值
const parseBaseValue = (raw: string): number | null => {
	const token = raw.trim();
	if (!token) return null;

	let sign = 1;
	let body = token;
	if (body.startsWith('-')) {
		sign = -1;
		body = body.slice(1).trim();
	} else if (body.startsWith('+')) {
		body = body.slice(1).trim();
	}

	let base = 10;
	if (/^0[bB]/.test(body)) {
		base = 2;
		body = body.slice(2);
	} else if (/^0[xX]/.test(body)) {
		base = 16;
		body = body.slice(2);
	} else if (/[a-fA-F]/.test(body)) {
		base = 16;
	}

	if (!body || body === '.') return null;

	const validDigitRe =
		base === 2 ? /^[01]+(\.[01]+)?$/ :
		base === 16 ? /^[0-9a-fA-F]+(\.[0-9a-fA-F]+)?$/ :
		/^[0-9]+(\.[0-9]+)?$/;

	if (!validDigitRe.test(body)) return null;

	const [intPart, fracPart = ''] = body.split('.');
	let value = parseInt(intPart, base);
	if (Number.isNaN(value)) return null;

	// 使用累除權值（power *= base），避免 Math.pow 負指數在多位數時的額外誤差
	let weight = 1 / base;
	for (let i = 0; i < fracPart.length; i++) {
		const digit = parseInt(fracPart[i], base);
		value += digit * weight;
		weight /= base;
	}

	return sign * value;
};

// 將數值轉為指定進制字串（不限定固定小數位數，盡量保留 JS number 精度）
const formatInBase = (value: number, target: 'bin' | 'hex' | 'dec'): string => {
	if (!Number.isFinite(value)) return String(value);

	const sign = value < 0 ? '-' : '';
	const absVal = Math.abs(value);

	if (target === 'dec') {
		return sign + String(absVal);
	}

	const base = target === 'bin' ? 2 : 16;
	const prefix = target === 'bin' ? '0b' : '0x';

	const intPart = Math.floor(absVal);
	let frac = absVal - intPart;

	const intStr = intPart.toString(base);
	if (frac === 0) {
		return `${sign}${prefix}${intStr}`;
	}

	// 安全上限設為 53（二進制尾數有效位數）或 16（十六進制位數），避免無限循環小數卡死
	const maxSteps = target === 'bin' ? 53 : 16;
	let fracChars = '';
	let prevFrac = -1;

	for (let i = 0; i < maxSteps && frac > 0; i++) {
		if (frac === prevFrac) break;
		prevFrac = frac;

		frac *= base;
		const digit = Math.min(base - 1, Math.floor(frac));
		fracChars += digit.toString(base);
		frac -= digit;
	}

	fracChars = fracChars.replace(/0+$/, '');
	return fracChars ? `${sign}${prefix}${intStr}.${fracChars}` : `${sign}${prefix}${intStr}`;
};

// 點擊 bin / hex / dec 時，轉換游標所在數值（支援算式與每行「=」後的計算結果）
const btnConvertBase = async (target: 'bin' | 'hex' | 'dec') => {
	const nativeTextArea = await refInputArea.value.$el.getInputElement();
	const text: string = nativeTextArea.value ?? '';
	const curPos = Math.max(0, Math.min(nativeTextArea.selectionStart ?? refCursorPos.value, text.length));
	const hitIdx = pickTargetIndex(text, curPos);

	const eqIdx = findEqualInLine(text, hitIdx);
	let range: { start: number; end: number } | null = null;

	if (eqIdx !== -1 && hitIdx > eqIdx) {
		let lineEnd = eqIdx;
		while (lineEnd < text.length && text[lineEnd] !== '\n') lineEnd++;
		range = findNumberRangeInBounds(text, hitIdx, eqIdx + 1, lineEnd);
	} else {
		range = findNumberRangeInBounds(text, hitIdx, 0, eqIdx !== -1 ? eqIdx : text.length);
	}

	if (!range) return;

	const targetText = text.slice(range.start, range.end);
	const numericValue = parseBaseValue(targetText);
	if (numericValue === null) return;

	const converted = formatInBase(numericValue, target);
	const updatedText = text.slice(0, range.start) + converted + text.slice(range.end);

	refExpression.value = updatedText;
	refActiveRange.value = { start: range.start, end: range.start + converted.length };
	await setCursorOnly(range.start + converted.length, updatedText);
};

const normalizeBasesForEval = (expr: string): string => {
	return expr.replace(/\b0[bB][01]+(?:\.[01]+)?|\b0[xX][0-9a-fA-F]+(?:\.[0-9a-fA-F]+)?/g, (match) => {
		const parsed = parseBaseValue(match);
		return parsed !== null ? String(parsed) : match;
	});
};

const splitTopLevelArgs = (argStr: string): string[] => {
	const args: string[] = [];
	let depth = 0;
	let lastIdx = 0;

	for (let i = 0; i < argStr.length; i++) {
		const ch = argStr[i];
		if (ch === '(') depth++;
		else if (ch === ')') depth--;
		else if (ch === ',' && depth === 0) {
			args.push(argStr.slice(lastIdx, i).trim());
			lastIdx = i + 1;
		}
	}
	args.push(argStr.slice(lastIdx).trim());
	return args.filter((s) => s.length > 0);
};

const replaceFuncCalls = (expr: string, funcName: 'sqrt' | 'abs'): string => {
	const pattern = `${funcName}(`;
	let result = expr;
	let searchFrom = 0;

	while (true) {
		const startIdx = result.indexOf(pattern, searchFrom);
		if (startIdx === -1) break;

		const openParenIdx = startIdx + funcName.length;
		let depth = 0;
		let closeParenIdx = -1;

		for (let i = openParenIdx; i < result.length; i++) {
			if (result[i] === '(') depth++;
			else if (result[i] === ')') {
				depth--;
				if (depth === 0) {
					closeParenIdx = i;
					break;
				}
			}
		}

		if (closeParenIdx === -1) {
			searchFrom = openParenIdx + 1;
			continue;
		}

		const innerRaw = result.slice(openParenIdx + 1, closeParenIdx);
		const innerNormalized = replaceFuncCalls(innerRaw, funcName);
		const args = splitTopLevelArgs(innerNormalized);

		let replacement = '';
		if (funcName === 'sqrt') {
			if (args.length >= 2) {
				replacement = `(Math.pow((${args[0]}), 1/(${args[1]})))`;
			} else if (args.length === 1) {
				replacement = `(Math.sqrt((${args[0]})))`;
			} else {
				replacement = result.slice(startIdx, closeParenIdx + 1);
			}
		} else {
			replacement = `(Math.abs((${args[0] ?? ''})))`;
		}

		result = result.slice(0, startIdx) + replacement + result.slice(closeParenIdx + 1);
		searchFrom = startIdx + replacement.length;
	}

	return result;
};

const prepareForEval = (expr: string): string => {
	const baseNormalized = normalizeBasesForEval(expr);
	const withSqrt = replaceFuncCalls(baseNormalized, 'sqrt');
	const withAbs = replaceFuncCalls(withSqrt, 'abs');
	return withAbs;
};

const btnCalc = async () => {
	const res = refExpression.value.trim().split(/\n+/);
	for (let i = 0; i < res.length; i++) {
		try {
			const expr = res[i].split('=')[0].trim();
			const readyExpr = prepareForEval(expr);
			res[i] = expr + ' = ' + Number(eval(readyExpr).toPrecision(12));
		} catch (e) {
			res[i] += ' = ' + 'error!';
		}
	}
	const nextText = res.join('\n') + '\n';
	refExpression.value = nextText;
	refCursorPos.value = nextText.length;
	refActiveRange.value = null;
	await syncBackdropMetrics();
};

const btnClear = async () => {
	refExpression.value = '';
	refCursorPos.value = 0;
	refActiveRange.value = null;
	await syncBackdropMetrics();
};

// 刪除光標前一個字元；若游標掉到 0，退回目前高亮區尾端（或文字尾端）避免刪不動
const btnDel = async () => {
	const areaNativeEl = await refInputArea.value.$el.getInputElement();
	const text: string = areaNativeEl.value ?? '';
	if (!text) {
		refCursorPos.value = 0;
		refActiveRange.value = null;
		return;
	}

	let curPos = Math.max(0, Math.min(areaNativeEl.selectionStart ?? refCursorPos.value, text.length));
	if (curPos === 0) {
		const fallback = refActiveRange.value ? refActiveRange.value.end : text.length;
		curPos = Math.max(0, Math.min(fallback, text.length));
	}
	if (curPos <= 0) return;

	const delIdx = curPos - 1;
	const updatedText = text.slice(0, delIdx) + text.slice(curPos);
	const nextPos = delIdx;

	const active = refActiveRange.value;
	if (active && active.end > active.start) {
		let nextStart = active.start;
		let nextEnd = active.end;
		if (delIdx < active.start) {
			nextStart = Math.max(0, active.start - 1);
			nextEnd = Math.max(nextStart, active.end - 1);
		} else if (delIdx < active.end) {
			nextEnd = Math.max(nextStart, active.end - 1);
		}
		refActiveRange.value = nextEnd > nextStart ? { start: nextStart, end: nextEnd } : null;
	}

	refExpression.value = updatedText;
	await setCursorOnly(nextPos, updatedText);
};

const btnInsert = async (expr: string) => {
	const areaNativeEl = await refInputArea.value.$el.getInputElement();
	const text: string = areaNativeEl.value ?? '';
	const curPos = Math.max(0, Math.min(areaNativeEl.selectionStart ?? refCursorPos.value, text.length));

	const updatedText = text.slice(0, curPos) + expr + text.slice(curPos);
	const nextPos = curPos + expr.length;

	const active = refActiveRange.value;
	if (active && active.end > active.start && curPos >= active.start && curPos <= active.end) {
		refActiveRange.value = { start: active.start, end: active.end + expr.length };
	}

	refExpression.value = updatedText;
	await setCursorOnly(nextPos, updatedText);
};

const btnToggleSign = async () => {
	const areaNativeEl = await refInputArea.value.$el.getInputElement();
	const text: string = areaNativeEl.value ?? '';
	const curPos = Math.max(0, Math.min(areaNativeEl.selectionStart ?? refCursorPos.value, text.length));
	const range = findNumberRangeAt(text, curPos);

	if (!range) {
		await btnInsert('-');
		return;
	}

	if (range.start > 0 && text[range.start - 1] === '-') {
		const updated = text.slice(0, range.start - 1) + text.slice(range.start);
		refExpression.value = updated;
		refActiveRange.value = { start: range.start - 1, end: range.end - 1 };
		await setCursorOnly(Math.max(0, curPos - 1), updated);
	} else {
		const updated = text.slice(0, range.start) + '-' + text.slice(range.start);
		refExpression.value = updated;
		refActiveRange.value = { start: range.start + 1, end: range.end + 1 };
		await setCursorOnly(curPos + 1, updated);
	}
};
</script>

<style scoped>
.editor-wrapper {
	position: relative;
	width: 100%;
	overflow: hidden;
}

.highlight-backdrop {
	position: absolute;
	top: 0;
	left: 0;
	white-space: pre-wrap;
	word-break: break-word;
	color: transparent;
	pointer-events: none;
	user-select: none;
	z-index: 0;
}

.token-highlight {
	background-color: rgba(255, 122, 24, 0.28);
	color: transparent;
	border-radius: 3px;
}

.editor-textarea {
	position: relative;
	z-index: 1;
	background: transparent;
	--background: transparent;
}
</style>
