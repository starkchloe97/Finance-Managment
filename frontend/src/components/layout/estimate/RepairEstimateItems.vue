<script setup>
import { money } from '@/utils/money'

const props = defineProps({
  form: { type: Object, required: true },
})

const updateLine = (item) => {
  const costPerUnit = Number(item.parts_cost || 0) + Number(item.labor_cost || 0)
  item.category = 'Repair'
  item.quantity = Math.max(1, Number(item.quantity || 1))
  item.cost_price = costPerUnit
  item.cost_total = item.quantity * costPerUnit
  item.sell_total = item.quantity * Number(item.sell_price || 0)
  item.profit = item.sell_total - item.cost_total
}

const addLine = () => {
  props.form.items.push({
    title: '',
    category: 'Repair',
    quantity: 1,
    cost_price: 0,
    sell_price: 0,
    parts_cost: 0,
    labor_cost: 0,
    cost_total: 0,
    sell_total: 0,
    profit: 0,
    remarks: '',
    vehicles: [],
  })
}

const removeLine = (index) => {
  if (props.form.items.length > 1) props.form.items.splice(index, 1)
}

props.form.items.forEach(updateLine)
</script>

<template>
  <div class="repair-lines">
    <div class="section-heading">
      <h3>Repair / maintenance details</h3>
      <p>Enter parts and labour costs, then set the customer price for each work item.</p>
    </div>

    <div class="repair-items">
      <div v-for="(item, index) in form.items" :key="index" class="repair-item">
        <div class="item-heading">
          <input
            v-model="item.title"
            :aria-label="`Work description for repair line ${index + 1}`"
            placeholder="Describe the repair"
          />
          <button
            type="button"
            class="remove-line"
            :disabled="form.items.length === 1"
            :aria-label="`Remove ${item.title || `repair line ${index + 1}`}`"
            @click="removeLine(index)"
          >
            Remove
          </button>
        </div>

        <div class="item-groups">
          <div class="price-group cost-group">
            <span class="group-label">Our cost</span>
            <div class="cost-inputs">
              <label class="repair-field">
                <span>Parts</span>
                <input
                  v-model.number="item.parts_cost"
                  aria-label="Parts cost"
                  class="numeric"
                  type="number"
                  min="0"
                  step="0.01"
                  @input="updateLine(item)"
                />
              </label>
              <label class="repair-field">
                <span>Labour</span>
                <input
                  v-model.number="item.labor_cost"
                  aria-label="Labour cost"
                  class="numeric"
                  type="number"
                  min="0"
                  step="0.01"
                  @input="updateLine(item)"
                />
              </label>
            </div>
            <div class="calculated-row">
              <span>Cost / unit</span>
              <strong>{{ money(item.cost_price) }}</strong>
            </div>
          </div>

          <div class="price-group sell-group">
            <span class="group-label">Customer price</span>
            <label class="repair-field">
              <span>Sell / unit</span>
              <input
                v-model.number="item.sell_price"
                aria-label="Sell price per unit"
                class="numeric"
                type="number"
                min="0"
                step="0.01"
                @input="updateLine(item)"
              />
            </label>
            <div class="calculated-row">
              <span>Line total</span>
              <strong>{{ money(item.sell_total) }}</strong>
            </div>
          </div>

          <div class="price-group profit-group">
            <span class="group-label">Profit</span>
            <strong :class="item.profit < 0 ? 'money-loss' : 'money-profit'">
              {{ money(item.profit) }}
            </strong>
          </div>
        </div>
      </div>
    </div>

    <button class="add-line" type="button" @click="addLine">+ Add repair item</button>
  </div>
</template>

<style scoped>
.section-heading {
  margin-bottom: var(--space-4);
}
.section-heading h3 {
  font-size: 15px;
  font-weight: 600;
  margin: 0;
}
.section-heading p {
  color: var(--text-muted);
  font-size: 13px;
  margin: 2px 0 0;
}
.repair-lines {
  container-type: inline-size;
}
.repair-item {
  border-bottom: 1px solid var(--border);
  padding: 12px 0;
}
.repair-item:first-child {
  padding-top: 0;
}
.item-heading {
  align-items: center;
  display: grid;
  gap: 8px;
  grid-template-columns: minmax(0, 1fr) auto;
}
.item-groups {
  align-items: start;
  display: grid;
  gap: 16px;
  grid-template-columns: minmax(0, 1.35fr) minmax(0, 1fr) minmax(120px, 0.65fr);
  margin-top: 10px;
}
.price-group {
  min-width: 0;
}
.group-label {
  color: var(--text-muted);
  display: block;
  font-size: 11px;
  font-weight: 600;
  margin-bottom: 6px;
}
.cost-inputs {
  display: grid;
  gap: 8px;
  grid-template-columns: repeat(2, minmax(0, 1fr));
}
.repair-field {
  display: grid;
  gap: 4px;
  min-width: 0;
}
.repair-field > span {
  color: var(--text-muted);
  font-size: 11px;
  font-weight: 600;
}
.repair-field input {
  box-sizing: border-box;
  min-width: 0;
  width: 100%;
  padding: 7px 8px;
}
.item-heading input {
  box-sizing: border-box;
  min-width: 0;
  padding: 7px 8px;
  width: 100%;
}
.calculated-row {
  align-items: center;
  display: flex;
  font-size: 12px;
  justify-content: space-between;
  margin-top: 6px;
}
.calculated-row span {
  color: var(--text-muted);
}
.calculated-row strong {
  color: var(--text-primary);
  font-variant-numeric: tabular-nums;
}
.profit-group > strong {
  display: block;
  font-size: 16px;
  font-variant-numeric: tabular-nums;
  padding-top: 8px;
}
.remove-line {
  padding: 3px;
}
.numeric {
  text-align: right;
}
.remove-line,
.add-line {
  background: transparent;
  border: 0;
  color: var(--accent);
  cursor: pointer;
  font: inherit;
}
.remove-line {
  font-size: 12px;
}
.remove-line:disabled {
  color: var(--text-muted);
  cursor: not-allowed;
}
.add-line {
  margin-top: 12px;
  padding: 4px 0;
  font-size: 13px;
  font-weight: 600;
}
.sr-only {
  height: 1px;
  margin: -1px;
  overflow: hidden;
  position: absolute;
  width: 1px;
  clip: rect(0, 0, 0, 0);
}
@container (max-width: 620px) {
  .item-groups {
    gap: 12px;
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
  .profit-group {
    align-items: center;
    display: flex;
    grid-column: 1 / -1;
    justify-content: space-between;
  }
  .profit-group > strong {
    padding-top: 0;
  }
}
@container (max-width: 400px) {
  .item-groups {
    grid-template-columns: minmax(0, 1fr);
  }
  .profit-group {
    grid-column: auto;
  }
}
</style>
