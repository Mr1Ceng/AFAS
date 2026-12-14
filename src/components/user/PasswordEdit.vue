<script setup lang="ts">
import { computed, onMounted, ref } from 'vue';
import { message } from 'ant-design-vue';
import { apiClient } from '@/utils/ApiClientHelper'
import { useAccountStore } from "@/stores/accountStore";
import { validateEmpty } from '@/utils/AntdHelper';

const props = defineProps<{
  userId: string
}>()
const emit = defineEmits<{
  (event: 'saveSuccess'): void;
  (event: 'cancel'): void;
}>();

const accountStore = useAccountStore();
const user = ref<any>({})
const oldPassword = ref<string>('')
const loading = ref<boolean>(false);

/** 是否在改自己的密码（P0-A4：本人改密必须校验原密码） */
const isSelf = computed(() => !props.userId || props.userId === accountStore.user.userId);

// #region 获取信息

const GetUserInfo = async () => {
  if (props.userId == "") {
    return;
  }
  try {
    const response = await apiClient.post('/User/GetUser/' + props.userId)
    if (response.status == 1) {
      user.value = response.data;
      user.value.password = ''
    }
  } catch (error) {
    console.error('请求失败:', error)
  }
}

const formRef = ref();
const WebAppResetPassword = async () => {
  try {
    if (formRef.value) {
      await formRef.value.validate();
    }
  } catch (error) {
    message.error("表单验证失败!");
    return;
  }
  if (isSelf.value && oldPassword.value.trim() === '') {
    message.error("请输入原密码");
    return;
  }
  loading.value = true;
  try {
    //P0-A4/E35：密码走请求体，不再拼在 URL 中
    const response = await apiClient.post('/Account/WebAppResetPassword', {
      userId: props.userId ?? '',
      newPassword: user.value.password,
      oldPassword: oldPassword.value,
    })
    if (response.status == 1) {
      message.success("保存成功！");
      emit("saveSuccess")
    }
  } catch (error) {
    console.error('请求失败:', error)
  } finally {
    loading.value = false;
  }
}

const Cancel = async () => {
  emit("cancel")
}

onMounted(() => {
  GetUserInfo();
})

//#endregion
</script>

<template>
  <div class="w-full h-full">
    <a-form ref="formRef" :model="user" :layout="'horizontal'" :label-col="{ style: { width: '80px' } }">
      <a-form-item v-if="user.userId" label="用户编码">
        <a-input v-model:value="user.userId" size="large" disabled />
      </a-form-item>
      <a-form-item label="用户姓名">
        <a-input v-model:value="user.userName" size="large" disabled />
      </a-form-item>
      <a-form-item label="账号">
        <a-input v-model:value="user.account" size="large" disabled />
      </a-form-item>
      <a-form-item v-if="isSelf" label="原密码" name="oldPassword">
        <a-input-password v-model:value="oldPassword" size="large" placeholder="修改本人密码时必须填写" />
      </a-form-item>
      <a-form-item label="新密码" name="password" :rules="[{ required: true, validator: validateEmpty('密码') }]">
        <a-input-password v-model:value="user.password" size="large" />
      </a-form-item>
      <a-form-item :span="24" style="text-align: right">
        <a-space :size="20">
          <a-button @click="Cancel">取消</a-button>
          <a-button type="primary" :loading="loading" @click="WebAppResetPassword">保存</a-button>
        </a-space>
      </a-form-item>
    </a-form>
  </div>
</template>

<style scoped></style>
