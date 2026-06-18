<script setup lang="ts">
import { computed, reactive, ref, watch } from "vue";

interface DispenseStep {
  key: string;
  label: string;
  icon: string;
  status: "pending" | "active" | "done" | "error";
  operator?: string;
  time?: string;
  remark?: string;
}

interface Prescription {
  id: string;
  patientName: string;
  recipeNo: string;
  department: string;
  doctor: string;
  createdAt: string;
  currentStepIndex: number;
  steps: DispenseStep[];
  errorSteps?: string[];
}

const mockPrescriptions: Prescription[] = [
  {
    id: "RX20260617001",
    patientName: "张三",
    recipeNo: "CF-20260617-001",
    department: "内科",
    doctor: "李医师",
    createdAt: "2026-06-17 09:15",
    currentStepIndex: 2,
    steps: [
      { key: "receive", label: "接方", icon: "📥", status: "done", operator: "王药师", time: "09:16" },
      { key: "review", label: "审方", icon: "🔍", status: "done", operator: "刘药师", time: "09:22" },
      { key: "weigh", label: "称量", icon: "⚖️", status: "active", operator: "陈药师", time: "09:30" },
      { key: "recheck", label: "复核", icon: "✅", status: "pending" },
      { key: "deliver", label: "发药", icon: "💊", status: "pending" }
    ]
  },
  {
    id: "RX20260617002",
    patientName: "李四",
    recipeNo: "CF-20260617-002",
    department: "中医科",
    doctor: "赵医师",
    createdAt: "2026-06-17 09:45",
    currentStepIndex: 1,
    errorSteps: ["review"],
    steps: [
      { key: "receive", label: "接方", icon: "📥", status: "done", operator: "王药师", time: "09:46" },
      { key: "review", label: "审方", icon: "🔍", status: "error", operator: "刘药师", time: "09:50", remark: "存在十八反配伍禁忌，请医师确认" },
      { key: "weigh", label: "称量", icon: "⚖️", status: "pending" },
      { key: "recheck", label: "复核", icon: "✅", status: "pending" },
      { key: "deliver", label: "发药", icon: "💊", status: "pending" }
    ]
  },
  {
    id: "RX20260617003",
    patientName: "王五",
    recipeNo: "CF-20260617-003",
    department: "针灸科",
    doctor: "孙医师",
    createdAt: "2026-06-17 10:02",
    currentStepIndex: 4,
    steps: [
      { key: "receive", label: "接方", icon: "📥", status: "done", operator: "王药师", time: "10:03" },
      { key: "review", label: "审方", icon: "🔍", status: "done", operator: "刘药师", time: "10:08" },
      { key: "weigh", label: "称量", icon: "⚖️", status: "done", operator: "陈药师", time: "10:20" },
      { key: "recheck", label: "复核", icon: "✅", status: "done", operator: "张药师", time: "10:35" },
      { key: "deliver", label: "发药", icon: "💊", status: "active", operator: "李药师", time: "10:40" }
    ]
  }
];

const prescriptions = ref<Prescription[]>(mockPrescriptions);
const selectedPrescriptionId = ref<string>(mockPrescriptions[0].id);

const selectedPrescription = computed(() => {
  return prescriptions.value.find(p => p.id === selectedPrescriptionId.value) || prescriptions.value[0];
});

const selectPrescription = (id: string) => {
  selectedPrescriptionId.value = id;
};

const advanceStep = () => {
  const p = prescriptions.value.find(pr => pr.id === selectedPrescriptionId.value);
  if (!p) return;
  if (p.currentStepIndex < p.steps.length - 1) {
    p.steps[p.currentStepIndex].status = "done";
    p.currentStepIndex++;
    p.steps[p.currentStepIndex].status = "active";
    const now = new Date();
    p.steps[p.currentStepIndex].time = `${String(now.getHours()).padStart(2, "0")}:${String(now.getMinutes()).padStart(2, "0")}`;
  }
};

const rollbackStep = () => {
  const p = prescriptions.value.find(pr => pr.id === selectedPrescriptionId.value);
  if (!p) return;
  if (p.currentStepIndex > 0) {
    p.steps[p.currentStepIndex].status = "pending";
    p.steps[p.currentStepIndex].time = undefined;
    p.steps[p.currentStepIndex].operator = undefined;
    p.currentStepIndex--;
    p.steps[p.currentStepIndex].status = "active";
  }
};

const toggleStepError = (stepKey: string) => {
  const p = prescriptions.value.find(pr => pr.id === selectedPrescriptionId.value);
  if (!p) return;
  const step = p.steps.find(s => s.key === stepKey);
  if (!step) return;
  if (step.status === "error") {
    step.status = stepKey === p.steps[p.currentStepIndex].key ? "active" : "pending";
    step.remark = undefined;
  } else if (step.status === "done" || step.status === "active" || step.status === "pending") {
    step.status = "error";
    step.remark = "该步骤存在异常，请核查处理";
  }
};

const project = {
  "id": "hxwin-61702",
  "port": 61702,
  "framework": "vue",
  "useElement": true,
  "title": "中药饮片调剂核对台",
  "subtitle": "处方药味核对、煎煮要求、配伍禁忌与剂量风险提示。",
  "stack": "Vue3 + Vite + TypeScript + Element Plus",
  "accent": "#6f5b2e",
  "filters": [
    "全部",
    "先煎",
    "后下",
    "包煎",
    "禁忌提示"
  ],
  "metrics": [
    [
      "待调剂处方",
      "18张"
    ],
    [
      "高剂量提醒",
      "3味"
    ],
    [
      "配伍禁忌",
      "2条"
    ],
    [
      "已核对药味",
      "86味"
    ]
  ],
  "fields": [
    "药名",
    "剂量",
    "单位",
    "煎煮要求",
    "风险提示",
    "核对状态"
  ],
  "records": [
    [
      "附子",
      "9",
      "g",
      "先煎45分钟",
      "十八反需核对",
      "未核对"
    ],
    [
      "薄荷",
      "6",
      "g",
      "后下",
      "常规",
      "已核对"
    ],
    [
      "车前子",
      "12",
      "g",
      "包煎",
      "剂量正常",
      "未核对"
    ]
  ],
  "details": [
    [
      "处方核对",
      "每味饮片按调剂顺序逐项勾选，保留药师确认时间。"
    ],
    [
      "禁忌提示",
      "内置十八反十九畏示例规则，触发后显示具体冲突药味。"
    ],
    [
      "总量统计",
      "自动汇总单剂重量和全方总重量，方便复称。"
    ]
  ],
  "chart": [
    38,
    52,
    70,
    45,
    61
  ],
  "form": [
    "药名",
    "剂量",
    "煎煮要求",
    "核对备注"
  ]
} as const;
const filter = ref<string>(project.filters[0]);
const selected = ref(0);
const drawerVisible = ref(false);
const medicineNotes = reactive<Record<string, string>>({});
const currentNote = ref("");
const exportPreviewVisible = ref(false);

const selectedMedicine = computed(() => {
  const row = rows.value[selected.value];
  if (!row) return null;
  return {
    name: row[0],
    dosage: row[1],
    unit: row[2],
    decoction: row[3],
    risk: row[4],
    checkStatus: row[5],
  };
});

watch(drawerVisible, (visible) => {
  if (visible && selectedMedicine.value) {
    currentNote.value = medicineNotes[selectedMedicine.value.name] ?? "";
  }
});

const hasRisk = (risk: string) => {
  if (!risk) return false;
  const safe = ["常规", "剂量正常", "无", "—", ""];
  return !safe.includes(risk);
};

const visibleRecords = computed(() => {
  if (filter.value === project.filters[0]) return project.records;
  return project.records.filter((row) => row.join(" ").includes(filter.value));
});
const rows = computed(() => visibleRecords.value);

watch(rows, (currentRows) => {
  if (!currentRows.length) {
    selected.value = 0;
    return;
  }
  if (selected.value >= currentRows.length) {
    selected.value = 0;
  }
});

const openDrawer = (index: number) => {
  selected.value = index;
  drawerVisible.value = true;
};

const saveNote = () => {
  if (!selectedMedicine.value) return;
  medicineNotes[selectedMedicine.value.name] = currentNote.value;
};

const beforeDrawerClose = (done: () => void) => {
  saveNote();
  done();
};

interface MedicineItem {
  name: string;
  dosage: string;
  unit: string;
  decoction: string;
  risk: string;
  checkStatus: string;
}

const medicineList = computed<MedicineItem[]>(() => {
  return project.records.map(row => ({
    name: row[0],
    dosage: row[1],
    unit: row[2],
    decoction: row[3],
    risk: row[4],
    checkStatus: row[5],
  }));
});

const totalDosage = computed(() => {
  let total = 0;
  medicineList.value.forEach(item => {
    const dose = parseFloat(item.dosage);
    if (!isNaN(dose)) {
      total += dose;
    }
  });
  return total.toFixed(1);
});

const riskSummary = computed(() => {
  const risks: string[] = [];
  medicineList.value.forEach(item => {
    if (hasRisk(item.risk) && !risks.includes(item.risk)) {
      risks.push(item.risk);
    }
  });
  return {
    count: medicineList.value.filter(item => hasRisk(item.risk)).length,
    types: risks,
  };
});

const checkTime = computed(() => {
  const now = new Date();
  const year = now.getFullYear();
  const month = String(now.getMonth() + 1).padStart(2, "0");
  const day = String(now.getDate()).padStart(2, "0");
  const hours = String(now.getHours()).padStart(2, "0");
  const minutes = String(now.getMinutes()).padStart(2, "0");
  const seconds = String(now.getSeconds()).padStart(2, "0");
  return `${year}-${month}-${day} ${hours}:${minutes}:${seconds}`;
});

const checkedCount = computed(() => {
  return medicineList.value.filter(item => item.checkStatus === "已核对").length;
});

const openExportPreview = () => {
  exportPreviewVisible.value = true;
};

const confirmExport = () => {
  const exportData = {
    处方编号: selectedPrescription.value.recipeNo,
    患者姓名: selectedPrescription.value.patientName,
    开方科室: selectedPrescription.value.department,
    开方医师: selectedPrescription.value.doctor,
    开方时间: selectedPrescription.value.createdAt,
    核对时间: checkTime.value,
    药味总数: medicineList.value.length,
    已核对数: checkedCount.value,
    总剂量: `${totalDosage.value}g`,
    风险摘要: {
      风险药味数: riskSummary.value.count,
      风险类型: riskSummary.value.types,
    },
    药味明细: medicineList.value.map(item => ({
      药名: item.name,
      剂量: item.dosage,
      单位: item.unit,
      煎煮要求: item.decoction,
      风险提示: item.risk,
      核对状态: item.checkStatus,
    })),
  };

  const jsonStr = JSON.stringify(exportData, null, 2);
  const blob = new Blob([jsonStr], { type: "application/json;charset=utf-8" });
  const url = URL.createObjectURL(blob);
  const link = document.createElement("a");
  link.href = url;
  link.download = `核对记录_${selectedPrescription.value.recipeNo}_${Date.now()}.json`;
  document.body.appendChild(link);
  link.click();
  document.body.removeChild(link);
  URL.revokeObjectURL(url);

  exportPreviewVisible.value = false;
};

const cancelExport = () => {
  exportPreviewVisible.value = false;
};
</script>

<template>
  <main class="app-shell" :style="{ '--accent': project.accent }">
    <header class="topbar">
      <div>
        <p class="eyebrow">{{ project.stack }}</p>
        <h1>{{ project.title }}</h1>
        <p class="subtitle">{{ project.subtitle }}</p>
      </div>
      <div class="port-card">
        <span>本地开发端口</span>
        <strong>{{ project.port }}</strong>
        <span>{{ project.id }}</span>
      </div>
    </header>

    <section class="workspace">
      <div>
        <div class="metric-grid">
          <article class="metric" v-for="item in project.metrics" :key="item[0]">
            <span>{{ item[0] }}</span>
            <strong>{{ item[1] }}</strong>
          </article>
        </div>

        <section class="panel kanban-panel">
          <div class="kanban-header">
            <div>
              <h2 class="kanban-title">处方调剂步骤看板</h2>
              <p class="kanban-subtitle">展示处方从接方到发药的全流程流转状态</p>
            </div>
            <div class="kanban-actions">
              <el-button size="small" @click="rollbackStep">上一步</el-button>
              <el-button type="primary" size="small" @click="advanceStep">下一步</el-button>
            </div>
          </div>

          <div class="prescription-tabs">
            <div
              v-for="p in prescriptions"
              :key="p.id"
              :class="['prescription-tab', { active: selectedPrescriptionId === p.id, 'has-error': p.steps.some(s => s.status === 'error') }]"
              @click="selectPrescription(p.id)"
            >
              <div class="tab-main">
                <span class="tab-name">{{ p.patientName }}</span>
                <span class="tab-no">{{ p.recipeNo }}</span>
              </div>
              <div class="tab-sub">
                <span>{{ p.department }} · {{ p.doctor }}</span>
                <el-tag v-if="p.steps.some(s => s.status === 'error')" type="danger" size="small" effect="light">异常</el-tag>
                <el-tag v-else type="success" size="small" effect="light">正常</el-tag>
              </div>
            </div>
          </div>

          <div class="prescription-info">
            <div class="info-row">
              <span class="info-label">处方编号</span>
              <span class="info-value">{{ selectedPrescription.recipeNo }}</span>
            </div>
            <div class="info-row">
              <span class="info-label">患者姓名</span>
              <span class="info-value">{{ selectedPrescription.patientName }}</span>
            </div>
            <div class="info-row">
              <span class="info-label">开方科室</span>
              <span class="info-value">{{ selectedPrescription.department }}</span>
            </div>
            <div class="info-row">
              <span class="info-label">开方医师</span>
              <span class="info-value">{{ selectedPrescription.doctor }}</span>
            </div>
            <div class="info-row">
              <span class="info-label">开方时间</span>
              <span class="info-value">{{ selectedPrescription.createdAt }}</span>
            </div>
          </div>

          <div class="steps-container">
            <div
              v-for="(step, index) in selectedPrescription.steps"
              :key="step.key"
              :class="['step-item', `step-${step.status}`]"
            >
              <div class="step-connector" v-if="index > 0">
                <div :class="['connector-line', { done: selectedPrescription.steps[index - 1].status === 'done' || selectedPrescription.steps[index - 1].status === 'active' }]"></div>
              </div>
              <div class="step-node" @click="toggleStepError(step.key)">
                <span class="step-icon">{{ step.icon }}</span>
              </div>
              <div class="step-content">
                <div class="step-label-row">
                  <span class="step-label">{{ step.label }}</span>
                  <el-tag v-if="step.status === 'done'" type="success" size="small">已完成</el-tag>
                  <el-tag v-else-if="step.status === 'active'" type="warning" size="small" effect="dark">进行中</el-tag>
                  <el-tag v-else-if="step.status === 'error'" type="danger" size="small">异常</el-tag>
                  <el-tag v-else size="small" type="info">待处理</el-tag>
                </div>
                <div class="step-meta" v-if="step.operator || step.time">
                  <span v-if="step.operator">操作人：{{ step.operator }}</span>
                  <span v-if="step.time">时间：{{ step.time }}</span>
                </div>
                <div class="step-remark" v-if="step.remark">
                  <el-alert :title="step.remark" type="error" :closable="false" show-icon size="small" />
                </div>
              </div>
            </div>
          </div>
        </section>

        <section class="panel">
          <h2>专业记录列表</h2>
          <div class="filters">
            <el-button v-for="item in project.filters" :key="item" :class="['chip', { active: filter === item }]" @click="filter = item">
              {{ item }}
            </el-button>
          </div>
          <table class="data-table">
            <thead>
              <tr><th v-for="field in project.fields" :key="field">{{ field }}</th></tr>
            </thead>
            <tbody>
              <tr v-for="(row, index) in rows" :key="row.join('-')" :class="{ selected: selected === index }" @click="openDrawer(index)">
                <td v-for="cell in row" :key="cell">{{ cell }}</td>
              </tr>
              <tr v-if="!rows.length" class="table-empty-row">
                <td :colspan="project.fields.length">暂无符合条件的药味记录</td>
              </tr>
            </tbody>
          </table>
        </section>

        <section class="panel">
          <h2>指标趋势</h2>
          <div class="chart" aria-label="指标趋势图">
            <div class="bar" v-for="(value, index) in project.chart" :key="index" :style="{ height: value + '%' }">
              <span>{{ value }}</span>
            </div>
          </div>
          <p class="mini-note">图表使用前端mock数据展示关键指标变化，适合作为后续接口联调的UI骨架。</p>
        </section>
      </div>

      <aside>
        <section class="panel">
          <h2>详情工作区</h2>
          <div class="detail-list">
            <div class="detail-item" v-for="item in project.details" :key="item[0]">
              <strong>{{ item[0] }}</strong>
              <p>{{ item[1] }}</p>
            </div>
          </div>
        </section>

        <section class="panel">
          <h2>快速录入</h2>
          <div class="form-grid">
            <label v-for="field in project.form" :key="field">{{ field }}<input :placeholder="'填写' + field" /></label>
            <textarea placeholder="补充专业备注"></textarea>
          </div>
          <div class="actions">
            <el-button type="primary">保存记录</el-button>
            <el-button @click="openExportPreview">导出JSON</el-button>
          </div>
        </section>
      </aside>
    </section>

    <el-drawer
      v-model="drawerVisible"
      :title="selectedMedicine ? selectedMedicine.name + ' — 药味详情' : '药味详情'"
      direction="rtl"
      size="380px"
      :before-close="beforeDrawerClose"
      class="medicine-drawer"
    >
      <template v-if="selectedMedicine">
        <div class="drawer-body">
          <div class="drawer-section">
            <div class="drawer-field">
              <span class="drawer-label">药名</span>
              <span class="drawer-value drawer-name">{{ selectedMedicine.name || '—' }}</span>
            </div>
            <div class="drawer-field">
              <span class="drawer-label">剂量</span>
              <span class="drawer-value">
                <template v-if="selectedMedicine.dosage">
                  {{ selectedMedicine.dosage }}{{ selectedMedicine.unit }}
                </template>
                <span v-else class="empty-hint">暂无剂量信息</span>
              </span>
            </div>
          </div>

          <div class="drawer-section">
            <h4 class="drawer-section-title">煎煮要求</h4>
            <div v-if="selectedMedicine.decoction" class="drawer-decoction">
              <el-tag type="warning" effect="plain">{{ selectedMedicine.decoction }}</el-tag>
            </div>
            <p v-else class="empty-hint">无特殊煎煮要求</p>
          </div>

          <div class="drawer-section">
            <h4 class="drawer-section-title">风险提示</h4>
            <div v-if="hasRisk(selectedMedicine.risk)" class="drawer-risk">
              <el-alert :title="selectedMedicine.risk" type="warning" :closable="false" show-icon />
            </div>
            <p v-else class="empty-hint">暂无风险提示</p>
          </div>

          <div class="drawer-section">
            <h4 class="drawer-section-title">核对状态</h4>
            <el-tag
              :type="selectedMedicine.checkStatus === '已核对' ? 'success' : 'info'"
              effect="dark"
              size="large"
            >
              {{ selectedMedicine.checkStatus || '未核对' }}
            </el-tag>
          </div>

          <div class="drawer-section">
            <h4 class="drawer-section-title">药师备注</h4>
            <el-input
              v-model="currentNote"
              type="textarea"
              :rows="3"
              placeholder="填写药师备注…"
              @blur="saveNote"
            />
          </div>
        </div>
      </template>
      <template v-else>
        <div class="drawer-empty">
          <p>暂无药味数据</p>
        </div>
      </template>
    </el-drawer>

    <el-dialog
      v-model="exportPreviewVisible"
      title="核对记录导出预览"
      width="720px"
      :close-on-click-modal="false"
      class="export-preview-dialog"
    >
      <div class="export-preview-content">
        <div class="preview-header">
          <div class="prescription-basic">
            <div class="basic-item">
              <span class="basic-label">处方编号</span>
              <span class="basic-value">{{ selectedPrescription.recipeNo }}</span>
            </div>
            <div class="basic-item">
              <span class="basic-label">患者姓名</span>
              <span class="basic-value">{{ selectedPrescription.patientName }}</span>
            </div>
            <div class="basic-item">
              <span class="basic-label">开方科室</span>
              <span class="basic-value">{{ selectedPrescription.department }}</span>
            </div>
            <div class="basic-item">
              <span class="basic-label">开方医师</span>
              <span class="basic-value">{{ selectedPrescription.doctor }}</span>
            </div>
          </div>
        </div>

        <div class="preview-summary">
          <div class="summary-card">
            <span class="summary-label">药味总数</span>
            <strong class="summary-value">{{ medicineList.length }} 味</strong>
          </div>
          <div class="summary-card">
            <span class="summary-label">已核对</span>
            <strong class="summary-value">{{ checkedCount }} 味</strong>
          </div>
          <div class="summary-card highlight">
            <span class="summary-label">总剂量</span>
            <strong class="summary-value">{{ totalDosage }} g</strong>
          </div>
          <div class="summary-card" :class="{ warning: riskSummary.count > 0 }">
            <span class="summary-label">风险药味</span>
            <strong class="summary-value">{{ riskSummary.count }} 味</strong>
          </div>
        </div>

        <div class="preview-section">
          <h3 class="section-title">风险摘要</h3>
          <div class="risk-content" v-if="riskSummary.types.length > 0">
            <el-tag
              v-for="(risk, index) in riskSummary.types"
              :key="index"
              type="warning"
              effect="light"
              class="risk-tag"
            >
              {{ risk }}
            </el-tag>
          </div>
          <p class="no-risk" v-else>
            暂无风险提示
          </p>
        </div>

        <div class="preview-section">
          <h3 class="section-title">核对时间</h3>
          <p class="check-time">{{ checkTime }}</p>
        </div>

        <div class="preview-section">
          <h3 class="section-title">药味列表</h3>
          <div class="medicine-table-wrapper">
            <table class="preview-medicine-table">
              <thead>
                <tr>
                  <th>序号</th>
                  <th>药名</th>
                  <th>剂量</th>
                  <th>煎煮要求</th>
                  <th>风险提示</th>
                  <th>核对状态</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="(item, index) in medicineList" :key="item.name">
                  <td class="col-index">{{ index + 1 }}</td>
                  <td class="col-name">{{ item.name }}</td>
                  <td class="col-dosage">{{ item.dosage }}{{ item.unit }}</td>
                  <td class="col-decoction">
                    <el-tag v-if="item.decoction && item.decoction !== '常规'" size="small" type="warning" effect="plain">
                      {{ item.decoction }}
                    </el-tag>
                    <span v-else class="muted">—</span>
                  </td>
                  <td class="col-risk">
                    <span v-if="hasRisk(item.risk)" class="risk-text">{{ item.risk }}</span>
                    <span v-else class="muted">常规</span>
                  </td>
                  <td class="col-status">
                    <el-tag
                      :type="item.checkStatus === '已核对' ? 'success' : 'info'"
                      size="small"
                      effect="dark"
                    >
                      {{ item.checkStatus }}
                    </el-tag>
                  </td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>
      </div>

      <template #footer>
        <div class="dialog-footer">
          <el-button @click="cancelExport">取消</el-button>
          <el-button type="primary" @click="confirmExport">确认导出</el-button>
        </div>
      </template>
    </el-dialog>
  </main>
</template>
