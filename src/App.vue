<script setup lang="ts">
import { computed, ref } from "vue";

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
const visibleRecords = computed(() => {
  if (filter.value === project.filters[0]) return project.records;
  return project.records.filter((row) => row.join(" ").includes(filter.value));
});
const rows = computed(() => visibleRecords.value.length ? visibleRecords.value : project.records);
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
              <tr v-for="(row, index) in rows" :key="row.join('-')" :class="{ selected: selected === index }" @click="selected = index">
                <td v-for="cell in row" :key="cell">{{ cell }}</td>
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
            <el-button>导出JSON</el-button>
          </div>
        </section>
      </aside>
    </section>
  </main>
</template>
