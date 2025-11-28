<template>
  <a-form class="antd-modal-form dashed-item-form" v-bind="formItemLayout">
    <div v-if="listItem?.length >= 1">
      <div v-for="(item, index) in listItem" class="flex w-full dashed-item">
        <a-row class="w-full">
          <a-col :span="20">
            <a-row>
              <a-col :span="24" v-for="inner in showFields">
                <a-form-item :label="inner.label">
                  <a-input disabled v-model:value="item[inner.valueName]" v-if="inner.type === 'input'" v-bind="inner.fieldOptions" />
                  <a-input-password
                    disabled
                    v-model:value="item[inner.valueName]"
                    v-if="inner.type === 'input-password'"
                    v-bind="inner.fieldOptions"
                  />
                  <a-date-picker
                    disabled
                    format="YYYY-MM-DD HH:mm:ss"
                    v-model:value="item[inner.valueName]"
                    v-else-if="inner.type === 'date'"
                    v-bind="inner.fieldOptions"
                  />
                  <a-switch disabled v-model:checked="item[inner.valueName]" v-else-if="inner.type === 'switch'" v-bind="inner.fieldOptions" />
                  <a-slider disabled v-model:value="item[inner.valueName]" v-else-if="inner.type === 'slider'" v-bind="inner.fieldOptions" />
                  <a-rate disabled v-model:value="item[inner.valueName]" v-else-if="inner.type === 'rate'" v-bind="inner.fieldOptions" />
                </a-form-item>
              </a-col>
            </a-row>
          </a-col>
          <a-col :span="4">
            <a-row>
              <a-col :span="24" class="flex justify-end items-end w-full h-full">
                <a-button class="mb-1 mr-2" type="dashed" :size="buttonSize" danger @click="muteItemOne(index)"><MinusOutlined /></a-button>
              </a-col>
            </a-row>
          </a-col>
        </a-row>
      </div>
    </div>
    <a-button type="dashed" :size="buttonSize" primary @click="addContactPhone" v-if="listItem?.length < maxSize"><PlusOutlined /></a-button>
  </a-form>
  <a-modal :title="formTitle" v-model:open="showAddContactOne" :width="modalWidth">
    <a-form class="antd-modal-form" v-bind="formItemLayout" ref="formRef">
      <slot :itemForm="itemForm" :bindFormItem="validateInfos" name="form"> </slot>
    </a-form>
    <template #footer>
      <a-button :size="buttonSize" @click="showAddContactOne = false" v-if="showCancel">{{ cancelText }}</a-button>
      <a-button type="primary" :size="buttonSize" @click="handleOkAddContactOne">{{ submitText }}</a-button>
    </template>
    <template #title>
      <div class="text-sm">{{ formTitle }}</div>
    </template>
  </a-modal>
</template>
<script setup lang="ts">
  import { defineProps, reactive, ref, watch } from 'vue';
  import { cloneDeep, isArray } from 'lodash-es';
  import { MinusOutlined, PlusOutlined } from '@ant-design/icons-vue';
  import { Form } from 'ant-design-vue';

  export interface FieldOption {
    label: string;
    valueName: string;
    fieldOptions: {};
    type: 'input' | 'input-password' | 'date' | 'switch' | 'slider' | 'rate' | 'row';
  }
  export interface RepeatableFormProps {
    showFields: FieldOption[];
    formValidatorRules: object;
    showFooter?: boolean;
    submitText?: string;
    cancelText?: string;
    showCancel?: boolean;
    submitting?: boolean;
    initDate?: object[];
    immediateValidate?: boolean;
    maxSize?: number;
    modalWidth?: number;
    formTitle?: string;
    buttonSize?: 'small' | 'middle';
  }
  const formItemLayout = {
    labelCol: { xs: { span: 24 }, sm: { span: 5 } },
    wrapperCol: { xs: { span: 24 }, sm: { span: 16 } },
  };
  const props = withDefaults(defineProps<RepeatableFormProps>(), {
    showFields: [],
    initDate: [],
    showFooter: true,
    submitText: '提交',
    cancelText: '取消',
    maxSize: 2,
    formTitle: '添加列表',
    showCancel: true,
    submitting: false,
    modalWidth: 800,
    immediateValidate: true,
    buttonSize: 'middle',
    formValidatorRules: {},
  });
  const emit = defineEmits(['onDataBack']);
  const formRef = ref();
  const listItem = ref([]);
  const showAddContactOne = ref(false);
  const itemForm = reactive({});
  const useForm = Form.useForm;
  const { formValidatorRules } = props;
  const { resetFields, validate, validateInfos } = useForm(itemForm, formValidatorRules, { immediate: false });
  const handleOkAddContactOne = async () => {
    try {
      // 触发表单验证
      await validate();
    } catch ({ errorFields }) {
      if (errorFields) {
        const firstField = errorFields[0];
        if (firstField) {
          formRef.value.scrollToField(firstField.name, { behavior: 'smooth', block: 'center' });
        }
      }
      return Promise.reject(errorFields);
    }

    const item = cloneDeep(itemForm);
    listItem.value.push(item);
    for (let itemFormKey in itemForm) {
      itemForm[itemFormKey] = '';
    }
    showAddContactOne.value = false;
  };
  const addContactPhone = () => {
    resetFields();
    showAddContactOne.value = true;
  };
  const muteItemOne = (index) => {
    listItem.value = listItem.value.filter((_, i) => i !== index);
  };
  const initData = (dateList) => {
    if (!isArray(dateList)) {
      return;
    }
    listItem.value = cloneDeep(dateList);
  };
  watch(
    () => listItem.value,
    (val) => {
      const result = cloneDeep(val);
      emit('onDataBack', result);
    },
    { deep: true, immediate: true }
  );
  defineExpose({
    initData,
  });
</script>

<style scoped lang="less">
  .dashed-item {
    justify-content: space-between;
    align-items: flex-start;
    border: 1px dashed #d9d9d9;
    border-radius: 8px;
    padding-top: 16px;
    padding-bottom: 0;
    margin-bottom: 8px;
  }
  .antd-modal-form {
    padding: 14px;
  }
  .dashed-item-form {
    padding: 0;
  }
  .w-full {
    width: 100%;
  }
  .flex {
    display: flex;
  }
  .justify-end {
    justify-content: flex-end;
  }
  .items-end {
    align-items: flex-end;
  }
  .h-full {
    height: 100%;
  }
  .mb-1 {
    margin-bottom: 0.25rem;
  }
  .mr-2 {
    margin-right: 0.5rem;
  }
</style>
