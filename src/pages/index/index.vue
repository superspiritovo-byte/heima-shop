<script setup lang="ts">
import { getHomeBannerAPI } from '@/services/home.ts'
import CustomNavbar from './components/CustomNavbar.vue'
import { onLoad } from '@dcloudio/uni-app'
import { ref } from 'vue'
import type { BannerItem } from '@/types/home.js'

//获取轮播图数据
const bannerlist = ref<BannerItem[]>([])
const getHomeBannerData = async () => {
  const res = await getHomeBannerAPI()
  bannerlist.value = res.result
}
//页面加载
onLoad(() => {
  getHomeBannerData()
})
</script>

<template>
  <!-- 自定义导航栏 -->
  <CustomNavbar />
  <!-- 自定义轮播图 -->
  <XtxSwiper :list="bannerlist" />
  <view class="index">index</view>
</template>

<style lang="scss">
//
</style>
