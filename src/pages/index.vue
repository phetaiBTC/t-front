<template>
  <div class="flex gap-2 flex-col">
    <h2>Make by <b><u>Phetsamay</u></b> 4CW1</h2>
    <div class="flex gap-3">
      <a-button type="primary" @click="download_Template">
        download template
      </a-button>

      <a-upload
        :custom-request="uploadExcel"
        :show-upload-list="false"
        :disabled="loading"
      >
        <a-button :loading="loading">
          <upload-outlined />
          Upload Excel → Download PDF
        </a-button>
      </a-upload>
    </div>
  </div>
</template>
<script setup lang="ts">
import { ref } from "vue";
import { message } from "ant-design-vue";
import { UploadOutlined } from "@ant-design/icons-vue";
// import bookTemplate from "../assets/Book1.xlsx";
const loading = ref(false);
const download_Template = () => {
  // const a = document.createElement("a");
  // a.href = bookTemplate;
  // a.download = "Book1.xlsx";
  // document.body.appendChild(a);
  // a.click();
  window.open("/Book1.xlsx");

  // a.remove();
};
const uploadExcel = async (options: any) => {
  const { file, onSuccess, onError } = options;

  loading.value = true;

  try {
    const formData = new FormData();
    formData.append("file", file);

    const response = await fetch(
      "https://t-production-3450.up.railway.app/import-excel",
      {
        method: "POST",
        body: formData,
      }
    );

    if (!response.ok) {
      throw new Error("Upload failed");
    }

    const blob = await response.blob();

    const url = window.URL.createObjectURL(blob);
    const a = document.createElement("a");
    a.href = url;
    a.download = "students.pdf";
    document.body.appendChild(a);
    a.click();
    a.remove();
    window.URL.revokeObjectURL(url);

    message.success("Upload & download success");
    onSuccess();
  } catch (err) {
    console.error(err);
    message.error("Upload failed");
    onError(err);
  } finally {
    loading.value = false;
  }
};

// const downloadTemplate = () => {
//   window.open("/template.xlsx");
// };
</script>
