<template>
  <div class="container mt-4">
    <h2 class="mb-3">รายชื่อนักศึกษา</h2>
    
    <div class="mb-3">
      <button class="btn btn-primary" @click="openAddModal">
        Add <i class="bi bi-plus-circle"></i>
      </button>
    </div>

    <table class="table table-bordered table-striped">
      <thead class="table-primary">
        <tr>
          <th>ID</th>
          <th>ชื่อ</th>
          <th>นามสกุล</th>
          <th>เบอร์โทร</th>
          <th>อีเมล</th>
          <th>แก้ไข/ลบ</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="studenttest in studenttests" :key="studenttest.student_id">
          <td>{{ studenttest.student_id }}</td>
          <td>{{ studenttest.first_name }}</td>
          <td>{{ studenttest.last_name }}</td>
          <td>{{ studenttest.phone }}</td>
          <td>{{ studenttest.email }}</td>
          <td>
            <button class="btn btn-warning btn-sm" @click="openEditModal(studenttest)">
              แก้ไข
            </button>
            |
            <button class="btn btn-danger btn-sm" @click="deleteStudenttest(studenttest.student_id)">
              ลบ
            </button>
          </td>
        </tr>
      </tbody>
    </table>

    <div v-if="loading" class="text-center"><p>กำลังโหลดข้อมูล...</p></div>
    <div v-if="error" class="alert alert-danger">{{ error }}</div>

    <!-- ✅ Modal ใช้ทั้งเพิ่ม/แก้ไข -->
    <div class="modal fade" id="editModal" tabindex="-1">
      <div class="modal-dialog">
        <div class="modal-content">
          <div class="modal-header">
            <h5 class="modal-title">{{ isEditMode ? "แก้ไขข้อมูลนักศึกษา" : "เพิ่มนักศึกษาใหม่" }}</h5>
            <button type="button" class="btn-close" data-bs-dismiss="modal"></button>
          </div>
          <div class="modal-body">
            <form @submit.prevent="saveStudenttest">
              <div class="mb-3">
                <label class="form-label">ชื่อ</label>
                <input v-model="editStudenttest.first_name" type="text" class="form-control" required>
              </div>
              <div class="mb-3">
                <label class="form-label">นามสกุล</label>
                <input v-model="editStudenttest.last_name" type="text" class="form-control" required>
              </div>
              <div class="mb-3">
                <label class="form-label">เบอร์โทร</label>
                <input v-model="editStudenttest.phone" type="text" class="form-control" required>
              </div>
              <div class="mb-3">
                <label class="form-label">อีเมล</label>
                <input v-model="editStudenttest.email" type="text" class="form-control" required>
              </div>

              <button type="submit" class="btn btn-success">
                {{ isEditMode ? "บันทึกการแก้ไข" : "เพิ่มนักศึกษา" }}
              </button>
            </form>
          </div>
        </div>
      </div>
    </div>

  </div>
</template>

<script>
import { ref, onMounted } from "vue";

export default {
  name: "StudenttestList",
  setup() {
    const studenttests = ref([]);
    const loading = ref(true);
    const error = ref(null);
    const editStudenttest = ref({});
    const isEditMode = ref(false);
    let editModal = null;

    const fetchStudenttests = async () => {
      try {
        const response = await fetch("http://localhost:8080/project_test/php_api/student_crud.php");
        const result = await response.json();

        if (result.success) {
          studenttests.value = result.data;
        } else {
          error.value = result.message;
        }
      } catch (err) {
        error.value = err.message;
      } finally {
        loading.value = false;
      }
    };

    onMounted(() => {
      fetchStudenttests();
      const modalEl = document.getElementById("editModal");
      editModal = new window.bootstrap.Modal(modalEl);
    });

    // ✅ เปิด Modal เพิ่มนักศึกษาใหม่
    const openAddModal = () => {
      isEditMode.value = false;
      editStudenttest.value = {
        first_name: "",
        last_name: "",
        phone: "",
        email: ""
        
      };
      editModal.show();
    };

    // ✅ เปิด Modal แก้ไขนักศึกษา
    const openEditModal = (studenttest) => {
      isEditMode.value = true;
      editStudenttest.value = { ...studenttest };
      editModal.show();
    };

    // ✅ ใช้ฟังก์ชันเดียวสำหรับทั้งเพิ่ม/แก้ไข
    const saveStudenttest = async () => {
      const url = "http://localhost:8080/project_test/php_api/student_crud.php";
      const method = isEditMode.value ? "PUT" : "POST";

      try {
        const response = await fetch(url, {
          method,
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify(editStudenttest.value)
        });

        const result = await response.json();

        if (result.success) {
          alert(result.message);
          fetchStudenttests();
          editModal.hide();
        } else {
          alert(result.message);
        }
      } catch (err) {
        alert("เกิดข้อผิดพลาด: " + err.message);
      }
    };

    // ✅ ลบนักศึกษา
    const deleteStudenttest = async (id) => {
      if (!confirm("คุณต้องการลบข้อมูลนี้ใช่หรือไม่?")) return;
      try {
        const response = await fetch("http://localhost:8080/project_test/php_api/student_crud.php", {
          method: "DELETE",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify({ student_id: id })
        });
        const result = await response.json();
        if (result.success) {
          studenttests.value = studenttests.value.filter(c => c.student_id !== id);
          alert(result.message);
        } else {
          alert(result.message);
        }
      } catch (err) {
        alert("เกิดข้อผิดพลาด: " + err.message);
      }
    };

    return {
      studenttests,
      loading,
      error,
      editStudenttest,
      isEditMode,
      openAddModal,
      openEditModal,
      saveStudenttest,
      deleteStudenttest
    };
  }
};
</script>
