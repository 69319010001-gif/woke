<template>
    <div class="main-wrapper">
        <h1>สมัครสมาชิก</h1>
        <form @submit="alert_data">
          <div class="form-group">
            <label>ชื่อ:</label>
            <input type="text" v-model="name_box" placeholder="กรอกชื่อ"/>
          </div>
          <div class="form-group">
            <label>นามสกุล:</label>
            <input type="text" v-model="surname_box" placeholder="กรอกนามสกุล"/>
          </div>
          <div class="form-group">
            <label>เพศ:</label>
            <input type="radio" v-model="sex" value="ชาย"> ชาย
            <input type="radio" v-model="sex" value="หญิง"> หญิง
          </div>
          <div class="form-group">
            <label>งานอดิเรก</label>
            <input type="checkbox" v-model="hobbies" value="เล่นกีฬา"> เล่นกีฬา
            <input type="checkbox" v-model="hobbies" value="อ่านหนังสือ"> อ่านหนังสือ
            <input type="checkbox" v-model="hobbies" value="เล่นเกม"> เล่นเกม
        </div>
        <div class="form-group">
            <label>การเดินทางมา</label>
            <select v-model="travel">
                <option disabled value="">เลือกการเดินทาง</option>
                <option value="เดิน">เดิน</option>
                <option value="รถยนต์">รถยนต์</option>
                <option value="รถจักรยานยนต์">รถจักรยานยนต์</option>
                <option value="รถสองแถว">รถสองแถว</option>
                <option value="รถเมล์">รถเมล์</option>
            </select>
        </div>
            <div class="form-group">
                <button type="submit">Click</button>


            </div>


        </form>


        <div>
            <div>
                <label>ชื่อ:<input type="text" v-model="name_box"/></label>
            </div>
            <div>
                <label>นามสกุล:<input type="text" v-model="surname_box"/></label>
            </div>
            <div>
                <label>เพศ:</label>
                <span>{{ sex }}</span>
            </div>
            <div>
                <label>งานอดิเรก:</label>
                <span>{{ hobbies.join(', ') }}</span>
            </div>
            <div>
                <label>การเดินทางมา:</label>
                <span>{{ travel }}</span>
            </div>
        </div>




    </div>
</template>
<script setup>
//เขียนโปรแกรม แบบ javascript
import { ref } from 'vue';
const name_box = ref('');
const surname_box = ref('');
const sex = ref('');
const hobbies = ref([]);
const travel = ref('');
const alert_data = () => {
//alert('ยินดีต้อนรับ คุณ' + name_box.value + ' '+surname_box.value+sex.value+'งานอดิเรกของคุณคือ'+hobbies.value+' และการเดินทางมาคือ'+travel.value);
   
}
</script>
<style scoped>
/*ตกแต่ง frontend ใช้ css */
.main-wrapper {
    width: 1200px;
    margin: 40px auto;
    padding: 30px;
    background-color: #f4f7f6;
    /* สีเทาอ่อนอมฟ้า สบายตา */
    border-radius: 12px;
    box-shadow: 0 4px 10px rgba(0, 0, 0, 0.05);
    font-family: sans-serif;
}


้้h1 {
    font-size: larger;
    color: brown;
}
.form-group{
    margin-bottom: 15px;
}
</style>
