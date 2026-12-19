Code listings 
Main.java 
package lhm.app; 
 
import lhm.model.*; import lhm.notification.*; 
import lhm.ocl.ConstraintViolationException; 
import lhm.system.LHMSystem; 
import java.time.LocalDate; 
 
public class Main { 
    public static void main(String[] args) {         EmailChannel email = new EmailChannel(); 
        LHMSystem sys = new LHMSystem(new PatientNotification(email), new 
PractitionerNotification(email)); 
        SeedData.load(sys); 
 
        System.out.println(sys.historyReport("C1001", LocalDate.of(2020, 1, 1), LocalDate.now())); 
 
        Appointment appt = sys.requestAppointment("C1001", Appointment.Channel.ONLINE); 
        TreatmentCourse tc = sys.startTreatmentCourse("C1001", appt.getAppointmentId());         String id = tc.getCourseId(); 
        System.out.println("Contact practitioner: " + tc.getContactPractitioner().getName()); 
 
        sys.estimateCost(id, 1800, 14);         sys.addTreatmentItem(id, new Consultation("I1", "Initial consultation", 80, true));         sys.addTreatmentItem(id, new Operation("I2", "Knee arthroscopy", 1000, 3));         try { 
            sys.addTreatmentItem(id, new Medicine("I3", "Penicillin", "tablet", 0.5, 20)); 
        } catch (ConstraintViolationException e) { 
            System.out.println("Allergy alert: " + e.getMessage()); 
        } 
        sys.addTreatmentItem(id, new Medicine("I4", "Ibuprofen", "tablet", 0.2, 30)); 
        System.out.println("Insured: " + sys.validateInsurance(id));         sys.confirmEstimate(id, true); 
 
        System.out.printf("Status %s | items %.2f | surcharge %.2f | total %.2f | insurer pays 
%.2f | client pays %.2f%n", 
                tc.getStatus(), tc.getItemsTotal(), tc.getSurcharge(), tc.getTotalFee(), 
                tc.getInsurerShare(), tc.getClientPayable()); 
        System.out.println("Course number: " + id);         System.out.println("--- Notifications ---"); 
        email.getSent().forEach(System.out::println); 
    } 
} 
 
 
 
 
 
 
 
 
Appointment.java 
package lhm.model; 
 
import lhm.ocl.Ocl; 
import java.time.LocalDateTime; 
 
public class Appointment { 
    public enum Channel { WALK_IN, ONLINE } 
    public enum Status { REQUESTED, CONFIRMED, CANCELLED } 
 
    private final String appointmentId;     private final Client client;     private final LocalDateTime dateTime;     private final Channel channel; 
    private Status status = Status.REQUESTED; 
    private TreatmentCourse course;          // multiplicity 0..1 
 
    public Appointment(String id, Client client, LocalDateTime dateTime, Channel channel) {         Ocl.pre(client != null, "PRE-AP-1", "An appointment belongs to exactly one client");         this.appointmentId = id; 
        this.client = client;         this.dateTime = dateTime; 
        this.channel = channel; 
    } 
 
    public void confirm() { 
        Ocl.pre(status == Status.REQUESTED, "PRE-AP-2", "Only a requested appointment can be confirmed"); 
        status = Status.CONFIRMED; 
        Ocl.post(status == Status.CONFIRMED, "POST-AP-1", "Appointment must be confirmed"); 
    } 
    public void cancel() { 
        Ocl.pre(status != Status.CANCELLED, "PRE-AP-3", "Appointment is already cancelled"); 
        status = Status.CANCELLED; 
    } 
    /** An appointment starts at most one course (0..1). */     public void linkCourse(TreatmentCourse c) { 
        Ocl.pre(course == null, "PRE-AP-4", "Appointment already started a course (multiplicity 0..1)"); 
        Ocl.pre(status == Status.CONFIRMED, "PRE-AP-5", "Appointment must be confirmed first"); 
        this.course = c; 
    } 
    public String getAppointmentId() { return appointmentId; }     public Client getClient() { return client; } 
    public LocalDateTime getDateTime() { return dateTime; }     public Channel getChannel() { return channel; }     public Status getStatus() { return status; } 
    public TreatmentCourse getCourse() { return course; } 
} 
 
 
Client.java 
package lhm.model; 
 
import java.time.LocalDate; 
import java.util.*; 
 
public class Client extends Person { 
    private final MedicalRecord medicalRecord = new MedicalRecord();       // composition 
1..1     private final List<InsurancePolicy> policies = new ArrayList<>();      // 0..*     private final List<TreatmentCourse> courses = new ArrayList<>();       // 0..* 
 
    public Client(String clientNo, String name, LocalDate dob, String contact) {         super(clientNo, name, dob, contact); 
    } 
    public String getClientNo() { return getPersonId(); }     public MedicalRecord getMedicalRecord() { return medicalRecord; }     public void addPolicy(InsurancePolicy p) { policies.add(p); }     public boolean hasInsurance() { return getActivePolicy() != null; } 
 
    public InsurancePolicy getActivePolicy() {         for (InsurancePolicy p : policies)             if (p.isValidOn(LocalDate.now())) return p;         return null; 
    } 
    public void addCourse(TreatmentCourse c) { courses.add(c); }     public List<TreatmentCourse> getCourses() { return Collections.unmodifiableList(courses); } 
    @Override public String getRole() { return "Client"; } 
} 
 
Clinicalreport 
 
package lhm.model; 
 
import java.time.LocalDate; 
 
/** Immutable clinical report that forms part of a MedicalRecord. */ public class ClinicalReport {     private final String reportId;     private final String category;     private final LocalDate date;     private final String summary; 
    private final String attachment; 
 
    public ClinicalReport(String reportId, String category, LocalDate date, String summary, String attachment) {         this.reportId = reportId;         this.category = category; 
        this.date = date;         this.summary = summary; 
        this.attachment = attachment; 
    } 
    public String getReportId() { return reportId; }     public String getCategory() { return category; }     public LocalDate getDate() { return date; }     public String getSummary() { return summary; }     public String getAttachment() { return attachment; } 
 
    @Override public String toString() { return date + " [" + category + "] " + summary; } 
} 
 
Consultant 
 
package lhm.model; 
 
import java.time.LocalDate; 
 
public class Consultant extends Practitioner {     private final String department; 
 
    public Consultant(String staffNo, String name, LocalDate dob, String contact, String specialism, String department) { 
        super(staffNo, name, dob, contact, specialism);         this.department = department; 
    } 
    public String getDepartment() { return department; }     @Override public String getRole() { return "Consultant"; } 
} 
 
Consultation  
package lhm.model; 
 
public class Consultation extends TreatmentItem {     private static final double CHECK_UP_SUPPLEMENT = 20.0;     private final boolean checkUp; 
 
    public Consultation(String id, String description, double baseFee, boolean checkUp) {         super(id, description, baseFee); 
        this.checkUp = checkUp; 
    } 
    @Override public double calculateFee() { return getBaseFee() + (checkUp ? 
CHECK_UP_SUPPLEMENT : 0); } 
} 
 
External provide 
package lhm.model; 
 
public class ExternalProvider {     private final String providerName; 
    private final double additionalCharge; 
 
    public ExternalProvider(String providerName, double additionalCharge) {         if (additionalCharge < 0) throw new IllegalArgumentException("charge must be >= 0");         this.providerName = providerName; 
        this.additionalCharge = additionalCharge; 
    } 
    public String getProviderName() { return providerName; }     public double quoteService() { return additionalCharge; } 
}
 
Insurance policy  
package lhm.model; 
 
import lhm.ocl.Ocl; import java.time.LocalDate; 
 
public class InsurancePolicy {     private final String policyNo;     private final Insurer insurer;     private final double coverLimit;     private final double surchargeRate; 
    private final LocalDate expiry; 
 
    InsurancePolicy(String policyNo, Insurer insurer, double coverLimit, double surchargeRate, LocalDate expiry) { 
        Ocl.inv(insurer != null, "INV-IP-1", "A policy is issued by exactly one insurer"); 
        Ocl.inv(coverLimit >= 0, "INV-IP-2", "coverLimit must be >= 0"); 
        Ocl.inv(surchargeRate >= 0 && surchargeRate <= 1, "INV-IP-3", "surchargeRate must be between 0 and 1");         this.policyNo = policyNo;         this.insurer = insurer;         this.coverLimit = coverLimit;         this.surchargeRate = surchargeRate; 
        this.expiry = expiry; 
    } 
    public boolean isValidOn(LocalDate d) { return !d.isAfter(expiry); }     public boolean covers(TreatmentItem item) { return item.calculateFee() <= coverLimit; }     public double calculateSurcharge(double chargeableTotal) { return chargeableTotal * surchargeRate; } 
    public double calculateInsurerShare(double total) { return Math.min(coverLimit, total); }     public String getPolicyNo() { return policyNo; }     public Insurer getInsurer() { return insurer; } 
} 
 
Insurer 
package lhm.model; 
 
import java.time.LocalDate; import java.util.HashMap; 
import java.util.Map; 
 
public class Insurer {     private final String insurerId;     private final String name; 
    private final Map<String, InsurancePolicy> issued = new HashMap<>(); 
 
    public Insurer(String insurerId, String name) { this.insurerId = insurerId; this.name = name; 
} 
 
    /** Factory: every policy is issued by exactly one insurer (multiplicity 1). */     public InsurancePolicy issuePolicy(String policyNo, double coverLimit, double surchargeRate, LocalDate expiry) { 
        InsurancePolicy p = new InsurancePolicy(policyNo, this, coverLimit, surchargeRate, expiry); 
        issued.put(policyNo, p); 
        return p; 
    } 
    public boolean validatePolicy(String policyNo) {         InsurancePolicy p = issued.get(policyNo); 
        return p != null && p.isValidOn(LocalDate.now()); 
    } 
    public String getInsurerId() { return insurerId; }     public String getName() { return name; } 
} 
 
Medicalreport 
package lhm.model; 
 
import java.time.LocalDate; 
import java.util.*; 
 
/** Medical history of one client. Composition: it cannot exist without its Client. */ public class MedicalRecord {     private final Set<String> allergies = new TreeSet<>();     private final List<ClinicalReport> reports = new ArrayList<>(); 
 
    public void addAllergy(String allergen) { allergies.add(allergen.trim().toLowerCase()); }     public Set<String> getAllergies() { return Collections.unmodifiableSet(allergies); }     public void addReport(ClinicalReport r) { reports.add(r); } 
    public List<ClinicalReport> getReports() { return Collections.unmodifiableList(reports); } 
 
    public Set<String> getCategories() {         Set<String> cats = new TreeSet<>(); 
        for (ClinicalReport r : reports) cats.add(r.getCategory());         return cats; 
    } 
 
    /** History by treatment category and time interval (inclusive). */ 
    public List<ClinicalReport> getHistory(String category, LocalDate from, LocalDate to) { 
        List<ClinicalReport> result = new ArrayList<>(); 
        for (ClinicalReport r : reports) {             boolean inRange = !r.getDate().isBefore(from) && !r.getDate().isAfter(to);             if (r.getCategory().equalsIgnoreCase(category) && inRange) result.add(r); 
        } 
        return result; 
    } 
 
    /** Returns the proposed medicines that match a recorded allergy. */     public List<String> checkAllergies(List<String> proposedMedicines) { 
        List<String> flags = new ArrayList<>();         for (String m : proposedMedicines) 
            if (allergies.contains(m.trim().toLowerCase())) flags.add(m);         return flags; 
    } 
} 
 
 
 
Medicine 
package lhm.model; 
 
public class Medicine extends TreatmentItem {     private static final double DISPENSING_FEE = 2.50; 
    private final String name;     private final String form;     private final double unitPrice; 
    private final int quantity; 
 
    public Medicine(String id, String name, String form, double unitPrice, int quantity) {         super(id, "Medicine: " + name, DISPENSING_FEE); 
        if (quantity <= 0) throw new IllegalArgumentException("quantity must be > 0");         this.name = name;         this.form = form;         this.unitPrice = unitPrice; 
        this.quantity = quantity; 
    } 
    public String getName() { return name; }     public String getForm() { return form; } 
    @Override public double calculateFee() { return unitPrice * quantity + getBaseFee(); } 
} 
 
Operation  package lhm.model; 
 
public class Operation extends TreatmentItem {     private final int complexity;     // 1..5 
 
    public Operation(String id, String description, double baseFee, int complexity) {         super(id, description, baseFee); 
        if (complexity < 1 || complexity > 5) throw new IllegalArgumentException("complexity must be 1..5"); 
        this.complexity = complexity; 
    } 
    @Override public double calculateFee() { return getBaseFee() * (1 + 0.25 * (complexity - 
1)); } 
} 
 
Person 
package lhm.model; 
 
import java.time.LocalDate; 
 
/** Abstract generalisation of Client and Practitioner (abstraction + inheritance). */ public abstract class Person {     private final String personId;     private final String name;     private final LocalDate dateOfBirth;     private String contact; 
 
    protected Person(String personId, String name, LocalDate dateOfBirth, String contact) { 
        if (personId == null || personId.isBlank() || name == null || name.isBlank())             throw new IllegalArgumentException("id and name are required");         this.personId = personId; 
        this.name = name;         this.dateOfBirth = dateOfBirth;         this.contact = contact; 
    } 
 
    public String getPersonId() { return personId; }     public String getName() { return name; } 
    public LocalDate getDateOfBirth() { return dateOfBirth; }     public String getContact() { return contact; } 
    public void updateContact(String contact) { this.contact = contact; } 
 
    /** Each subclass states its role (polymorphism). */     public abstract String getRole(); 
} 
 
 
Practioner package lhm.model; 
 
import java.time.LocalDate; 
 
public abstract class Practitioner extends Person { 
    private final String specialism; 
    private boolean available = true; 
 
    protected Practitioner(String staffNo, String name, LocalDate dob, String contact, String specialism) {         super(staffNo, name, dob, contact); 
        this.specialism = specialism; 
    } 
    public String getStaffNo() { return getPersonId(); }     public String getSpecialism() { return specialism; }     public boolean isAvailable() { return available; } 
    public void setAvailable(boolean available) { this.available = available; } 
} 
 
prescription 
package lhm.model; 
 
import lhm.ocl.Ocl; 
 
public class Prescription {     public enum Status { ACTIVE, SUSPENDED, CANCELLED } 
 
    private final String prescriptionId;     private final Medicine medicine;     private final boolean repeat;     private Status status = Status.ACTIVE;     private int repeatCount = 0; 
 
    public Prescription(String prescriptionId, Medicine medicine, boolean repeat) {         Ocl.pre(medicine != null, "PRE-RX-0", "A prescription needs a medicine (multiplicity 
1..*)");         this.prescriptionId = prescriptionId;         this.medicine = medicine;         this.repeat = repeat; 
    } 
    public void suspend() { 
        Ocl.pre(status == Status.ACTIVE, "PRE-RX-1", "Only an active prescription can be suspended"); 
        status = Status.SUSPENDED; 
        Ocl.post(status == Status.SUSPENDED, "POST-RX-1", "Prescription must be suspended"); 
    } 
    public void cancel() { 
        Ocl.pre(status != Status.CANCELLED, "PRE-RX-2", "Prescription is already cancelled"); 
        status = Status.CANCELLED; 
        Ocl.post(status == Status.CANCELLED, "POST-RX-2", "Prescription must be cancelled"); 
    } 
    public Prescription generateRepeat() { 
        Ocl.pre(status == Status.ACTIVE, "PRE-RX-3", "Repeats only come from an active prescription");         repeatCount++; 
        return new Prescription(prescriptionId + "-R" + repeatCount, medicine, true); 
    } 
    public String getPrescriptionId() { return prescriptionId; }     public Medicine getMedicine() { return medicine; }     public boolean isRepeat() { return repeat; }     public Status getStatus() { return status; } 
} 
 
Surgeon package lhm.model; 
 
import java.time.LocalDate; 
 
public class Surgeon extends Practitioner { 
    private final String theatreLicence; 
 
    public Surgeon(String staffNo, String name, LocalDate dob, String contact, String specialism, String theatreLicence) { 
        super(staffNo, name, dob, contact, specialism);         if (theatreLicence == null || theatreLicence.isBlank())          // OCL INV-SG-1             throw new IllegalArgumentException("A surgeon needs a theatre licence");         this.theatreLicence = theatreLicence; 
    } 
    public String getTheatreLicence() { return theatreLicence; } 
    @Override public String getRole() { return "Surgeon"; } 
} 
 
 
 
 
 
 
 
 
 
Treatment course 
package lhm.model; 
 
import lhm.ocl.Ocl; import java.time.LocalDate; 
import java.util.*; 
 
/** 
*	Aggregate root of the use case "Start New Treatment Course". 
*	Every public mutator checks its OCL pre-conditions, performs the change,  * checks its post-conditions and finally re-checks the class invariants. 
 */ 
public class TreatmentCourse { 
    public enum Status { PENDING, ACTIVE, SUSPENDED, CANCELLED, COMPLETED } 
 
    private final String courseId; 
    private final Client client;                                  // exactly 1     private final Appointment appointment;                        // exactly 1     private Practitioner contactPractitioner;     private final List<Practitioner> team = new ArrayList<>();    // 1..* once allocated     private final List<TreatmentItem> items = new ArrayList<>();  // composition 0..*     private final List<Prescription> prescriptions = new ArrayList<>();     private final List<ExternalProvider> externalProviders = new ArrayList<>();     private InsurancePolicy policy;                               // 0..1     private Status status = Status.PENDING; 
    private LocalDate startDate;     private LocalDate completionDate;     private int plannedDuration;     private double estimatedCost;     private double finalCost;     private double restartFees;     private boolean estimateAgreed; 
    private String cancelReason; 
 
    public TreatmentCourse(String courseId, Client client, Appointment appointment) {         Ocl.pre(client != null, "PRE-TC-1", "A course belongs to exactly one client"); 
        Ocl.pre(appointment != null && appointment.getClient() == client, "PRE-TC-2", 
                "The appointment must belong to the same client");         this.courseId = courseId;         this.client = client; 
        this.appointment = appointment;         appointment.linkCourse(this);         client.addCourse(this); 
        checkInvariants(); 
    }  
    // ---------------- Use-case operations (OCL pre/post) ---------------- 
 
    public void assignContactPractitioner(Practitioner p) { 
        Ocl.pre(status == Status.PENDING, "PRE-ALLOC-1", "Allocation only while the course is pending"); 
        Ocl.pre(p != null && p.isAvailable(), "PRE-ALLOC-2", "Practitioner must exist and be available"); 
        contactPractitioner = p;         if (!team.contains(p)) team.add(p);         Ocl.post(contactPractitioner == p && team.contains(p), "POST-ALLOC-1", "Contact practitioner is in the team"); 
        checkInvariants(); 
    } 
 
    public void addTeamMember(Practitioner p) { 
        Ocl.pre(p != null && !team.contains(p), "PRE-TEAM-1", "Practitioner must be non-null and not already in the team"); 
        Ocl.pre(status == Status.PENDING || status == Status.ACTIVE, "PRE-TEAM-2", 
"Course must be open");         team.add(p); 
        Ocl.post(team.contains(p), "POST-TEAM-1", "Practitioner added"); 
    } 
 
    public void setEstimate(double cost, int days) { 
        Ocl.pre(status == Status.PENDING, "PRE-EST-1", "Estimate is set while the course is pending"); 
        Ocl.pre(cost >= 0 && days > 0, "PRE-EST-2", "cost >= 0 and duration > 0");         Ocl.pre(contactPractitioner != null, "PRE-EST-3", "The contact practitioner estimates the cost");         estimatedCost = cost;         plannedDuration = days; 
        Ocl.post(estimatedCost == cost && plannedDuration == days, "POST-EST-1", 
"Estimate stored"); 
        checkInvariants(); 
    } 
 
    public void addItem(TreatmentItem item) { 
        Ocl.pre(item != null, "PRE-ITEM-1", "Item must not be null"); 
        Ocl.pre(status == Status.PENDING || status == Status.ACTIVE, "PRE-ITEM-2", "Items only on an open course"); 
        Ocl.pre(allergyFlags(item).isEmpty(), "PRE-ITEM-3", 
                "Medicine conflicts with a recorded allergy of the client");         int sizeBefore = items.size(); 
        items.add(item); 
        Ocl.post(items.contains(item) && items.size() == sizeBefore + 1, "POST-ITEM-1", "Item added exactly once"); 
        checkInvariants(); 
    } 
 
    public void addPrescription(Prescription rx) { 
        Ocl.pre(rx != null, "PRE-RXC-1", "Prescription must not be null"); 
        Ocl.pre(status == Status.PENDING || status == Status.ACTIVE, "PRE-RXC-2", 
"Prescriptions only on an open course"); 
        Ocl.pre(allergyFlags(rx.getMedicine()).isEmpty(), "PRE-RXC-3", "Prescribed medicine conflicts with an allergy");         prescriptions.add(rx); 
        Ocl.post(prescriptions.contains(rx), "POST-RXC-1", "Prescription added"); 
    } 
 
    public void addExternalService(ExternalProvider provider) { 
        Ocl.pre(provider != null, "PRE-EXT-1", "Provider must not be null"); 
        Ocl.pre(status == Status.PENDING || status == Status.ACTIVE, "PRE-EXT-2", "Course must be open"); 
        externalProviders.add(provider); 
    } 
 
    public void setPolicy(InsurancePolicy p) { 
        Ocl.pre(p != null && p.isValidOn(LocalDate.now()), "PRE-POL-1", "Policy must be valid"); 
        Ocl.pre(status == Status.PENDING, "PRE-POL-2", "Insurance is validated while pending"); 
        policy = p; 
    } 
 
    /** Client agrees to the estimate: the course becomes Active. */     public void activate() { 
        Ocl.pre(status == Status.PENDING, "PRE-ACT-1", "Only a pending course can be activated"); 
        Ocl.pre(contactPractitioner != null && plannedDuration > 0, "PRE-ACT-2",                 "A contact practitioner and an estimate are needed before activation");         estimateAgreed = true;         status = Status.ACTIVE;         startDate = LocalDate.now(); 
        Ocl.post(status == Status.ACTIVE && startDate != null && estimateAgreed, "POSTACT-1", 
                "Course is active with a start date");         checkInvariants(); 
    } 
 
    public void cancel(String reason) { 
        Ocl.pre(status != Status.COMPLETED && status != Status.CANCELLED, "PRE-CAN-
1", 
                "A completed or cancelled course cannot be cancelled");         status = Status.CANCELLED;         cancelReason = reason; 
        Ocl.post(status == Status.CANCELLED, "POST-CAN-1", "Course is cancelled"); 
    } 
 
    public void suspend() { 
        Ocl.pre(status == Status.ACTIVE, "PRE-SUS-1", "Only an active course can be suspended"); 
        status = Status.SUSPENDED; 
        Ocl.post(status == Status.SUSPENDED, "POST-SUS-1", "Course is suspended"); 
    } 
 
    public void restart(double fee) { 
        Ocl.pre((status == Status.SUSPENDED || status == Status.CANCELLED) && startDate 
!= null, 
                "PRE-RST-1", "Only a previously started, suspended or cancelled course can restart"); 
        Ocl.pre(fee > 0, "PRE-RST-2", "A restart fee must be charged"); 
        double feesBefore = restartFees;                                  // OCL: restartFees@pre         restartFees += fee;         status = Status.ACTIVE; 
        Ocl.post(status == Status.ACTIVE && restartFees == feesBefore + fee, "POST-RST-1", 
                "Course active and restart fee added");         checkInvariants(); 
    } 
 
    public void changeDuration(int days) { 
        Ocl.pre(days > 0, "PRE-DUR-1", "Duration must be positive"); 
        Ocl.pre(status != Status.CANCELLED && status != Status.COMPLETED, "PRE-DUR-
2", 
                "Duration cannot change on a closed course"); 
        plannedDuration = days; 
        Ocl.post(plannedDuration == days, "POST-DUR-1", "Duration updated");         checkInvariants(); 
    } 
 
    public void complete(double finalCost) { 
        Ocl.pre(status == Status.ACTIVE, "PRE-COM-1", "Only an active course can be completed"); 
        Ocl.pre(finalCost >= 0, "PRE-COM-2", "Final cost must be >= 0");         this.finalCost = finalCost;         completionDate = LocalDate.now();         status = Status.COMPLETED; 
        Ocl.post(status == Status.COMPLETED && completionDate != null && this.finalCost == finalCost, 
                "POST-COM-1", "Final cost and completion date recorded");         checkInvariants(); 
    }  
    // ---------------- Costing (polymorphism) ---------------- 
 
    public double getItemsTotal() { 
        return items.stream().mapToDouble(TreatmentItem::calculateFee).sum();   // dynamic dispatch 
    } 
    public double getExternalCharges() { 
        return externalProviders.stream().mapToDouble(ExternalProvider::quoteService).sum(); 
    } 
    public double getSurcharge() { 
        return policy == null ? 0 : policy.calculateSurcharge(getItemsTotal() + getExternalCharges()); 
    } 
    public double getTotalFee() { return getItemsTotal() + getExternalCharges() + getSurcharge() + restartFees; }     public double getInsurerShare() { return policy == null ? 0 : policy.calculateInsurerShare(getTotalFee()); } 
    public double getClientPayable() { return getTotalFee() - getInsurerShare(); } 
 
    // ---------------- Invariants ---------------- 
 
    private List<String> allergyFlags(TreatmentItem item) { 
        if (item instanceof Medicine m) 
            return client.getMedicalRecord().checkAllergies(List.of(m.getName()));         return List.of(); 
    } 
 
    private void checkInvariants() { 
        Ocl.inv(client != null, "INV-TC-1", "client is mandatory"); 
        Ocl.inv(estimatedCost >= 0 && plannedDuration >= 0, "INV-TC-2", "estimate and duration are not negative"); 
        Ocl.inv(status != Status.ACTIVE || (contactPractitioner != null && estimateAgreed && plannedDuration > 0), 
                "INV-TC-3", "an active course has a practitioner, an agreed estimate and a duration"); 
        Ocl.inv(contactPractitioner == null || team.contains(contactPractitioner), "INV-TC-4", 
                "the contact practitioner belongs to the team"); 
        Ocl.inv(status != Status.COMPLETED || (completionDate != null && finalCost >= 0                 && !completionDate.isBefore(startDate)), "INV-TC-5", "completed course has final cost and valid dates"); 
        for (TreatmentItem i : items) 
            Ocl.inv(allergyFlags(i).isEmpty(), "INV-TC-6", "no medicine may match a client allergy"); 
    }  
    // ---------------- Getters (encapsulation) ----------------     public String getCourseId() { return courseId; }     public Client getClient() { return client; } 
    public Appointment getAppointment() { return appointment; }     public Practitioner getContactPractitioner() { return contactPractitioner; }     public List<Practitioner> getTeam() { return Collections.unmodifiableList(team); }     public List<TreatmentItem> getItems() { return Collections.unmodifiableList(items); }     public List<Prescription> getPrescriptions() { return Collections.unmodifiableList(prescriptions); }     public Status getStatus() { return status; }     public LocalDate getStartDate() { return startDate; }     public LocalDate getCompletionDate() { return completionDate; }     public int getPlannedDuration() { return plannedDuration; }     public double getEstimatedCost() { return estimatedCost; }     public double getFinalCost() { return finalCost; }     public double getRestartFees() { return restartFees; }     public String getCancelReason() { return cancelReason; } 
} 
 
 
Treatment item 
package lhm.model; 
 
/** Abstract treatment item. Subclasses supply their own fee rule (polymorphism). */ public abstract class TreatmentItem {     private final String itemId;     private final String description; 
    private final double baseFee; 
 
    protected TreatmentItem(String itemId, String description, double baseFee) {         if (baseFee < 0) throw new IllegalArgumentException("baseFee must be >= 0");   // OCL INV-IT-1 
        this.itemId = itemId;         this.description = description; 
        this.baseFee = baseFee; 
    } 
    public String getItemId() { return itemId; }     public String getDescription() { return description; }     protected double getBaseFee() { return baseFee; } 
 
    public abstract double calculateFee(); 
} 
Vaccination  
package lhm.model; 
 
public class Vaccination extends TreatmentItem { 
    private final double vaccineCost; 
 
    public Vaccination(String id, String vaccineType, double baseFee, double vaccineCost) {         super(id, "Vaccination: " + vaccineType, baseFee);         this.vaccineCost = vaccineCost; 
    } 
    @Override public double calculateFee() { return getBaseFee() + vaccineCost; } 
} 
 
Email channel package lhm.notification; 
public class EmailChannel extends LoggingChannel { @Override protected String label() { return "EMAIL"; } } 
 
logging channel 
package lhm.notification; 
 
import java.util.*; 
 
/** Shared base for the demo channels: records what would have been sent. */ public abstract class LoggingChannel implements NotificationChannel { 
    private final List<String> sent = new ArrayList<>();     protected abstract String label(); 
 
    @Override public boolean deliver(String address, String subject, String body) { 
        if (address == null || address.isBlank()) return false; 
        sent.add(label() + " to " + address + " | " + subject + " | " + body);         return true; 
    } 
    public List<String> getSent() { return Collections.unmodifiableList(sent); } 
} 
 
Notifcationchannel 
package lhm.notification; 
 
/** Implementor of the Bridge pattern. */ public interface NotificationChannel {     boolean deliver(String address, String subject, String body); 
} 
 
Notifcationservice 
package lhm.notification; 
 
import lhm.model.Person; 
 
/** Abstraction of the Bridge pattern: holds a reference to the implementor. */ public abstract class NotificationService { 
    private NotificationChannel channel; 
 
    protected NotificationService(NotificationChannel channel) { setChannel(channel); }     public void setChannel(NotificationChannel channel) {          // can be switched at run time         if (channel == null) throw new IllegalArgumentException("channel required");         this.channel = channel; 
    } 
    protected NotificationChannel channel() { return channel; }     public abstract boolean send(Person recipient, String message); 
} 
 
Patientnoctication 
package lhm.notification; 
 
import lhm.model.*; 
 
public class PatientNotification extends NotificationService { 
    public PatientNotification(NotificationChannel channel) { super(channel); } 
 
    @Override public boolean send(Person r, String message) { 
        return channel().deliver(r.getContact(), "LHM patient notice", message); 
    } 
    public boolean sendCostEstimate(TreatmentCourse c) { 
        return send(c.getClient(), String.format("Course %s: estimated cost GBP %.2f over %d days.", 
                c.getCourseId(), c.getEstimatedCost(), c.getPlannedDuration())); 
    } 
    public boolean sendAppointmentConfirmation(Appointment a) { 
        return send(a.getClient(), "Your appointment " + a.getAppointmentId() + " is confirmed for " + a.getDateTime()); 
    } 
} 
 
Portalchannel  package lhm.notification; 
public class PortalChannel extends LoggingChannel { @Override protected String label() { return "PORTAL"; } } 
 
 
practionerchannel  
package lhm.notification; 
 
import lhm.model.*; 
 
public class PractitionerNotification extends NotificationService { 
    public PractitionerNotification(NotificationChannel channel) { super(channel); } 
 
    @Override public boolean send(Person r, String message) { 
        return channel().deliver(r.getContact(), "LHM practitioner notice", message); 
    } 
    public boolean notifyAllocation(TreatmentCourse c) { 
        return send(c.getContactPractitioner(), 
                "You are the contact practitioner for course " + c.getCourseId() + " (client " + c.getClient().getName() + ")."); 
    } 
    public boolean notifyCourseChange(TreatmentCourse c) { 
return send(c.getContactPractitioner(), "Course " + c.getCourseId() + " changed. Status: " + c.getStatus()); 
    } 
} 
 
Smschannel  package lhm.notification; 
public class SmsChannel extends LoggingChannel { @Override protected String label() { return "SMS"; } } 
 
 
testrunner 
package lhm.test; 
 
import lhm.app.SeedData; import lhm.model.*; import lhm.notification.*; 
import lhm.ocl.ConstraintViolationException; import lhm.system.*; import java.time.LocalDate; import java.time.LocalDateTime; 
import java.util.List; 
import java.util.Objects; 
 
/** Plain-Java test runner (no JUnit). Run this class's main() to execute every test. */ public class TestRunner { 
    private static int passed = 0, failed = 0; 
 
    interface Check { void run() throws Exception; } 
 
    // ---------- tiny test framework ----------     static void test(String name, Check c) { 
        try { c.run(); passed++; System.out.println("PASS  " + name); } 
        catch (Throwable t) { failed++; System.out.println("FAIL  " + name + "  ->  " + t); } 
    } 
    static void assertTrue(boolean b, String msg) { if (!b) throw new AssertionError(msg); }     static void assertEq(Object expected, Object actual) { 
        if (!Objects.equals(expected, actual)) throw new AssertionError("expected " + expected + " but was " + actual); 
    } 
    static void assertNear(double expected, double actual) { 
        if (Math.abs(expected - actual) > 0.001) throw new AssertionError("expected " + expected + " but was " + actual); 
    } 
    static void assertThrows(Class<? extends Throwable> type, Check c) {         try { c.run(); } catch (Throwable t) {             if (type.isInstance(t)) return; 
            throw new AssertionError("expected " + type.getSimpleName() + " but got " + t); 
        } 
        throw new AssertionError("expected " + type.getSimpleName() + " but nothing was thrown"); 
    } 
    /** Runs the code, expects an OCL violation and returns the rule id (e.g. PRE-ACT-2). */     static String ruleOf(Check c) {         try { c.run(); } 
catch (ConstraintViolationException e) { return e.getRuleId(); } 
        catch (Exception e) { throw new AssertionError("wrong exception: " + e); }         throw new AssertionError("expected an OCL violation but nothing was thrown"); 
    }  
    // ---------- fixture for the unit tests (replaces @BeforeEach) ----------     static class Fx { 
        Client client = new Client("C1", "Test Client", LocalDate.of(1990, 1, 1), 
"t@example.com"); 
        Surgeon surgeon = new Surgeon("S1", "Dr S", LocalDate.of(1980, 1, 1), "s@lhm.org", "Ortho", "TL-1"); 
        TreatmentCourse tc; 
        Fx() { 
            client.getMedicalRecord().addAllergy("penicillin"); 
            Appointment a = new Appointment("A1", client, LocalDateTime.now(), Appointment.Channel.WALK_IN); 
            a.confirm();             tc = new TreatmentCourse("TC1", client, a); 
        } 
        void ready() { tc.assignContactPractitioner(surgeon); tc.setEstimate(1000, 10); } 
    } 
 
    // ---------- integration fixture ----------     static EmailChannel email;     static LHMSystem sys;     static void freshSystem() {         email = new EmailChannel(); 
        sys = new LHMSystem(new PatientNotification(email), new 
PractitionerNotification(email)); 
        SeedData.load(sys); 
    } 
    static TreatmentCourse start(String clientNo) { 
        Appointment a = sys.requestAppointment(clientNo, Appointment.Channel.WALK_IN);         return sys.startTreatmentCourse(clientNo, a.getAppointmentId()); 
    } 
 
    public static void main(String[] args) { 
        System.out.println("=== UNIT TESTS: OCL rules on TreatmentCourse ==="); 
 
        test("newCourseIsPending", () -> { 
            assertEq(TreatmentCourse.Status.PENDING, new Fx().tc.getStatus()); 
        }); 
        test("activateWithoutEstimateViolatesPre (PRE-ACT-2)", () -> {             Fx f = new Fx();             assertEq("PRE-ACT-2", ruleOf(() -> f.tc.activate())); 
        }); 
        test("activateSetsStatusAndStartDate (POST-ACT-1)", () -> {             Fx f = new Fx(); f.ready(); f.tc.activate(); 
            assertEq(TreatmentCourse.Status.ACTIVE, f.tc.getStatus());             assertTrue(f.tc.getStartDate() != null, "start date missing"); 
        }); 
        test("unavailablePractitionerRejected (PRE-ALLOC-2)", () -> {             Fx f = new Fx(); f.surgeon.setAvailable(false); 
            assertEq("PRE-ALLOC-2", ruleOf(() -> f.tc.assignContactPractitioner(f.surgeon))); 
        }); 
test("estimateNeedsContactPractitioner (PRE-EST-3)", () -> {             Fx f = new Fx(); 
            assertEq("PRE-EST-3", ruleOf(() -> f.tc.setEstimate(500, 5))); 
        }); 
        test("negativeEstimateRejected (PRE-EST-2)", () -> {             Fx f = new Fx(); f.tc.assignContactPractitioner(f.surgeon);             assertEq("PRE-EST-2", ruleOf(() -> f.tc.setEstimate(-1, 5))); 
        }); 
        test("addItemIncreasesSizeByOne (POST-ITEM-1)", () -> { 
            Fx f = new Fx(); f.tc.addItem(new Consultation("I1", "Consult", 80, false));             assertEq(1, f.tc.getItems().size()); 
        }); 
        test("allergicMedicineRejected (PRE-ITEM-3 / BR5)", () -> {             Fx f = new Fx(); 
            assertEq("PRE-ITEM-3", ruleOf(() -> f.tc.addItem(new Medicine("I2", "Penicillin", "tablet", 1, 5)))); 
        }); 
        test("changeDurationPostcondition (POST-DUR-1)", () -> {             Fx f = new Fx(); f.ready(); f.tc.changeDuration(21);             assertEq(21, f.tc.getPlannedDuration()); 
        }); 
        test("nonPositiveDurationRejected (PRE-DUR-1)", () -> {             Fx f = new Fx(); f.ready(); 
            assertEq("PRE-DUR-1", ruleOf(() -> f.tc.changeDuration(0))); 
        }); 
        test("restartAddsFee (POST-RST-1 / BR6)", () -> { 
            Fx f = new Fx(); f.ready(); f.tc.activate(); f.tc.suspend(); f.tc.restart(50);             assertEq(TreatmentCourse.Status.ACTIVE, f.tc.getStatus());             assertNear(50.0, f.tc.getRestartFees()); 
        }); 
        test("restartRequiresFee (PRE-RST-2)", () -> { 
            Fx f = new Fx(); f.ready(); f.tc.activate(); f.tc.suspend();             assertEq("PRE-RST-2", ruleOf(() -> f.tc.restart(0))); 
        }); 
        test("cannotRestartCourseNeverStarted (PRE-RST-1)", () -> {             Fx f = new Fx(); f.tc.cancel("declined"); 
            assertEq("PRE-RST-1", ruleOf(() -> f.tc.restart(50))); 
        }); 
        test("completeRecordsFinalCostAndDate (POST-COM-1)", () -> {             Fx f = new Fx(); f.ready(); f.tc.activate(); f.tc.complete(950);             assertEq(TreatmentCourse.Status.COMPLETED, f.tc.getStatus());             assertNear(950, f.tc.getFinalCost());             assertTrue(f.tc.getCompletionDate() != null, "completion date missing"); 
        }); 
        test("cannotCancelCompletedCourse (PRE-CAN-1)", () -> {             Fx f = new Fx(); f.ready(); f.tc.activate(); f.tc.complete(900);             assertEq("PRE-CAN-1", ruleOf(() -> f.tc.cancel("x"))); 
        }); 
        test("appointmentStartsOnlyOneCourse (PRE-AP-4 / BR7)", () -> {             Fx f = new Fx(); Appointment used = f.tc.getAppointment(); 
            assertEq("PRE-AP-4", ruleOf(() -> new TreatmentCourse("TC2", f.client, used))); 
        }); 
        test("policySurchargeRateBetweenZeroAndOne (INV-IP-3)", () -> {             Insurer ins = new Insurer("I", "Ins"); 
assertEq("INV-IP-3", ruleOf(() -> ins.issuePolicy("P", 100, 1.5, LocalDate.of(2030, 1, 
1)))); 
        }); 
        test("surgeonNeedsLicence (INV-SG-1)", () -> {             assertThrows(IllegalArgumentException.class, 
                    () -> new Surgeon("S9", "X", LocalDate.of(1980, 1, 1), "x@x", "Ortho", "")); 
        }); 
 
        System.out.println("\n=== POLYMORPHISM AND COST TESTS ==="); 
 
        test("eachSubclassUsesItsOwnFeeRule", () -> {             List<TreatmentItem> items = List.of(                     new Operation("1", "Op", 1000, 3),                     new Vaccination("2", "Flu", 30, 15),                     new Consultation("3", "Check-up", 80, true),                     new Medicine("4", "Ibuprofen", "tab", 0.2, 30));             double[] expected = {1500, 45, 100, 8.5}; 
            for (int i = 0; i < items.size(); i++) assertNear(expected[i], items.get(i).calculateFee()); 
        }); 
        test("courseTotalIncludesSurchargeExternalAndInsurerShare (BR3, BR4)", () -> { 
            Client c = new Client("C1", "A", LocalDate.of(1990, 1, 1), "a@a"); 
            Insurer ins = new Insurer("I", "Ins"); 
            c.addPolicy(ins.issuePolicy("P1", 1500, 0.10, LocalDate.of(2030, 1, 1))); 
            Appointment a = new Appointment("A1", c, LocalDateTime.now(), Appointment.Channel.ONLINE); 
            a.confirm(); 
            TreatmentCourse tc = new TreatmentCourse("TC1", c, a);             tc.addItem(new Operation("1", "Op", 1000, 3));             tc.addItem(new Consultation("2", "Consult", 80, true));             tc.addExternalService(new ExternalProvider("St Mary's", 200));             tc.setPolicy(c.getActivePolicy()); 
            assertNear(1800, tc.getItemsTotal() + tc.getExternalCharges());             assertNear(180, tc.getSurcharge());             assertNear(1980, tc.getTotalFee());             assertNear(1500, tc.getInsurerShare()); 
            assertNear(480, tc.getClientPayable()); 
        }); 
 
        System.out.println("\n=== BRIDGE PATTERN TESTS ==="); 
 
        test("sameAbstractionWorksWithAnyChannel", () -> { 
            Client client = new Client("C1", "A", LocalDate.of(1990, 1, 1), "07700 900123"); 
            EmailChannel em = new EmailChannel(); 
            SmsChannel sms = new SmsChannel(); 
            PatientNotification n = new PatientNotification(em);             assertTrue(n.send(client, "hello"), "email send failed");             n.setChannel(sms);             assertTrue(n.send(client, "hello again"), "sms send failed");             assertEq(1, em.getSent().size());             assertEq(1, sms.getSent().size()); 
            assertTrue(sms.getSent().get(0).startsWith("SMS"), "not an SMS"); 
        }); 
        test("missingAddressIsNotDelivered", () -> { 
            Client noContact = new Client("C2", "B", LocalDate.of(1990, 1, 1), ""); assertTrue(!new PatientNotification(new PortalChannel()).send(noContact, "x"), "should not deliver"); 
        }); 
        test("nullChannelRejected", () -> { 
            assertThrows(IllegalArgumentException.class, () -> new PatientNotification(null)); 
        }); 
 
        System.out.println("\n=== INTEGRATION TESTS (LHMSystem facade + seed data) ==="); 
 
        test("mainSuccessScenarioInsuredClient", () -> {             freshSystem(); 
            TreatmentCourse tc = start("C1001"); 
            String id = tc.getCourseId(); 
            assertTrue(tc.getContactPractitioner() != null, "no practitioner");             sys.estimateCost(id, 1800, 14);             sys.addTreatmentItem(id, new Consultation("I1", "Consult", 80, true));             sys.addTreatmentItem(id, new Operation("I2", "Knee", 1000, 3));             assertTrue(sys.validateInsurance(id), "insurance should be valid");             sys.confirmEstimate(id, true); 
            assertEq(TreatmentCourse.Status.ACTIVE, tc.getStatus()); 
            assertNear(1600, tc.getItemsTotal());             assertNear(1760, tc.getTotalFee());             assertNear(260, tc.getClientPayable()); 
            assertTrue(email.getSent().size() >= 3, "expected at least 3 notifications"); 
        }); 
        test("selfPayClientHasNoSurcharge", () -> {             freshSystem(); 
            TreatmentCourse tc = start("C1002");             sys.estimateCost(tc.getCourseId(), 200, 3);             sys.addTreatmentItem(tc.getCourseId(), new Vaccination("V1", "Flu", 30, 15));             assertTrue(!sys.validateInsurance(tc.getCourseId()), "should be self-pay");             assertNear(45, tc.getTotalFee()); 
        }); 
        test("clientNotRegisteredFails (alt flow 2a)", () -> {             freshSystem(); 
            assertThrows(LhmException.class, () -> sys.requestAppointment("C9999", 
Appointment.Channel.ONLINE)); 
        }); 
        test("allergyAlertBlocksMedicine (alt flow 3a)", () -> {             freshSystem(); 
            TreatmentCourse tc = start("C1001"); 
            assertThrows(ConstraintViolationException.class, 
                    () -> sys.addTreatmentItem(tc.getCourseId(), new Medicine("M", "Penicillin", "tab", 1, 5))); 
        }); 
        test("declinedEstimateCancelsCourse (alt flow 8a)", () -> {             freshSystem(); 
            TreatmentCourse tc = start("C1002");             sys.estimateCost(tc.getCourseId(), 100, 2);             sys.confirmEstimate(tc.getCourseId(), false);             assertEq(TreatmentCourse.Status.CANCELLED, tc.getStatus());             assertEq("Estimate declined by client", tc.getCancelReason()); 
        }); 
        test("noPractitionerAvailableEndsUseCaseWithoutCourse (alt flow 4a)", () -> { LHMSystem empty = new LHMSystem(new PatientNotification(new EmailChannel()), 
                    new PractitionerNotification(new EmailChannel())); 
            Client c = empty.registerClient("X", LocalDate.of(1990, 1, 1), "x@x"); 
            Appointment a = empty.requestAppointment(c.getClientNo(), 
Appointment.Channel.ONLINE); 
            assertThrows(LhmException.class, () -> empty.startTreatmentCourse(c.getClientNo(), a.getAppointmentId()));             assertEq(Appointment.Status.CANCELLED, a.getStatus()); 
        }); 
        test("historyReportGroupsByCategoryAndInterval", () -> {             freshSystem(); 
            String report = sys.historyReport("C1001", LocalDate.of(2023, 1, 1), LocalDate.now());             assertTrue(report.contains("Back pain review"), "recent report missing");             assertTrue(!report.contains("Appendectomy"), "old report should be outside interval"); 
            assertTrue(report.contains("penicillin"), "allergy missing"); 
        }); 
        test("prescriptionSuspendCancelAndRepeat (BR8)", () -> {             freshSystem(); 
            TreatmentCourse tc = start("C1002"); 
            Prescription rx = sys.prescribe(tc.getCourseId(), new Medicine("M", "Ibuprofen", "tab", 0.2, 30), false); 
            Prescription repeat = sys.generateRepeatPrescription(tc.getCourseId(), rx.getPrescriptionId());             assertTrue(repeat.isRepeat(), "should be a repeat");             sys.suspendPrescription(rx.getPrescriptionId());             assertEq(Prescription.Status.SUSPENDED, rx.getStatus());             assertThrows(ConstraintViolationException.class, () -> sys.suspendPrescription(rx.getPrescriptionId()));             sys.cancelPrescription(rx.getPrescriptionId()); 
            assertEq(Prescription.Status.CANCELLED, rx.getStatus()); 
        }); 
        test("restartChargesFeeAndListShowsCourses (BR6)", () -> {             freshSystem(); 
            TreatmentCourse tc = start("C1002"); 
            String id = tc.getCourseId();             sys.estimateCost(id, 100, 2);             sys.confirmEstimate(id, true);             sys.suspendTreatment(id); 
            assertNear(LHMSystem.RESTART_FEE, sys.restartTreatment(id));             assertEq(1, sys.listTreatmentCourses().size()); 
        }); 
 
        System.out.println("\n========================================="); 
        System.out.println("RESULT: " + passed + " passed, " + failed + " failed, " + (passed + failed) + " total"); 
        System.out.println("========================================="); 
    } 
} 
 
Ocl  
 
package lhm.ocl; 
 
/** Thrown when an OCL invariant, pre-condition or post-condition is violated. */ public class ConstraintViolationException extends RuntimeException {     public enum Kind { INVARIANT, PRECONDITION, POSTCONDITION } 
 
    private final Kind kind; 
    private final String ruleId; 
 
    public ConstraintViolationException(Kind kind, String ruleId, String message) {         super(kind + " " + ruleId + " violated: " + message);         this.kind = kind; 
        this.ruleId = ruleId; 
    } 
    public Kind getKind() { return kind; } 
    public String getRuleId() { return ruleId; } 
} 

