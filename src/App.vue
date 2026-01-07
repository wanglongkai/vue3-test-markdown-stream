<script setup lang="ts">
	import MarkdownRender, {setCustomComponents} from 'markstream-vue'
import { streamContent } from './markdowncontent'
import 'markstream-vue/index.css'
import EChartsBlockNode from './custom-node/EChartsBlockNode.vue'
import ThinkingNode from './custom-node/ThinkingNode.vue'

setCustomComponents({
	thinking: ThinkingNode,
	echarts:EChartsBlockNode
})
</script>

<template>
	<div class="mdbox">
		 <MarkdownRender :content="streamContent"  :custom-html-tags="['thinking', 'echarts']"/>
	</div>
</template>

<style scoped>
.mdbox{
	width: 1000px;
	margin: 0 auto;
	border: 1px solid red;
	padding: 15px;
	border-radius: 15px;
	:deep(.border-b){
		border-bottom: 1px solid #cbd5e1;
	}
}
</style>