<template>
  <a-col :span="24">
    <a-form-item label="测试" id="BizFamilyRelationForm-endTime" name="endTime">
      <RepeatableFormGroup
        :maxSize="2"
        :formTitle="'测试增加'"
        :modalWidth="600"
        :button-size="'middle'"
        :form-validator-rules="validatorRules"
        @on-data-back="
          (args) => {
            console.log(args);
          }
        "
        :show-fields="[
          { label: '时间', type: 'input', valueName: 'endTime', fieldOptions: {} },
          {
            label: '开关',
            type: 'switch',
            valueName: 'open',
            fieldOptions: {
              checkedValue: 'TRUE',
              unCheckedValue: 'FALSE',
            },
          },
          {
            label: '滑块',
            type: 'slider',
            valueName: 'sliderValue',
            fieldOptions: {
              min: 0,
              max: 200,
              marks: marks,
            },
          },
          {
            label: '滑块',
            type: 'rate',
            valueName: 'rate',
            fieldOptions: {
              count: 10,
            },
          },
        ]"
      >
        <template #form="{ itemForm, bindFormItem }">
          <a-row>
            <a-col :span="24">
              <a-form-item label="名字" id="name" v-bind="bindFormItem.name" name="name">
                <a-input placeHolder="请输入名字" v-model:value="itemForm.name" />
              </a-form-item>
              <a-form-item label="时间" id="BizFamilyRelationForm-endTime" name="endTime">
                <a-date-picker show-time v-model:value="itemForm.endTime" format="YYYY-MM-DD HH:mm:ss" />
              </a-form-item>
              <a-form-item label="开关" id="BizFamilyRelationForm-switch" name="switch">
                <a-switch v-model:checked="itemForm.open" :checked-value="'TRUE'" :unChecked-value="'FALSE'" />
              </a-form-item>
              <a-form-item label="滑块" id="BizFamilyRelationForm-sliderValue" name="sliderValue">
                <a-slider v-model:value="itemForm.sliderValue" :marks="marks" :min="0" :max="200" />
              </a-form-item>
              <a-form-item label="评分" id="BizFamilyRelationForm-rate" name="rate">
                <a-rate v-model:value="itemForm.rate" :count="10" />
              </a-form-item>
            </a-col>
          </a-row>
        </template>
      </RepeatableFormGroup>
    </a-form-item>
  </a-col>
</template>
<script setup lang="ts">
  import RepeatableFormGroup from '@/components/RepeatableFormGroup/RepeatableFormGroup.vue';
  import { reactive, ref } from 'vue';

  const validatorRules = reactive({
    name: [{ required: true, message: '请输入广告名称!' }],
    filePath: [{ required: true, message: '请输入文件路径!' }],
    applyStatus: [{ required: true, message: '请选择审核状态!' }],
  });
  const marks = ref<Record<number, any>>({
    0: '最低',
    37: '偏低',
    100: {
      style: {
        color: '#f50',
      },
      label: '过高',
    },
    200: {
      style: {
        color: '#ff0000',
      },
      label: '危险',
    },
  });
</script>

<style scoped lang="less"></style>
